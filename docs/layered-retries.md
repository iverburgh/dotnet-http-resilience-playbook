# Layered retries

An HTTP retry is one layer. A background worker usually has more: the message broker redelivers, a
scheduler tries again later, a circuit breaker stops trying altogether. Each layer is good at a
different time scale. Stack them carelessly and one failed call becomes dozens of attempts on a
dependency that is already struggling.

## The layers

```mermaid
flowchart TB
    H["1 · HTTP pipeline<br/>seconds: transient retries, Retry-After waits"]
    B["2 · Message redelivery<br/>minutes: abandon, redeliver, max delivery count"]
    S["3 · Scheduled retry<br/>hours: re-enqueue with a delay"]
    C["4 · Circuit breaker<br/>stop: the dependency is down"]
    DLQ[(Dead-letter queue<br/>a person looks)]
    H -- still failing --> B
    B -- still failing --> S
    S -- still failing --> DLQ
    C -. stops 1–3 while open .- H
```

| Layer | Time scale | Handles | Owned by |
|---|---|---|---|
| HTTP pipeline | seconds | a dropped connection, a restarting pod, a 429 with a short `Retry-After` | this library |
| Message redelivery | minutes | a dependency that is down for a few minutes | the broker: abandon, and let `MaxDeliveryCount` (for example 5) decide |
| Scheduled retry | hours | a maintenance window, a partner that is down for the afternoon | your code: re-enqueue with a scheduled time, or a retry topic |
| Circuit breaker | until it recovers | a dependency that is down: stop *all* callers from trying | see the [circuit breaker playbook](https://github.com/iverburgh/azure-functions-circuit-breaker-playbook) |
| Dead-letter queue | — | a message no retry will fix | a person |

## Rules

**Keep the HTTP layer short.** A message handler holds a lock on its message. An HTTP pipeline that
retries for nine minutes inside a five-minute lock loses the lock, the message is delivered again
elsewhere, and now two workers call the dependency for the same message. Set the
[total timeout](timeouts.md) well below the lock duration, and leave the long waits to the broker.

**Classify the error, then choose the layer.** After the HTTP pipeline gives up, decide:

| Outcome | Next |
|---|---|
| a transient failure that survived the HTTP retries | abandon: let the broker redeliver |
| throttling exhausted (`IsThrottleExhausted()` or `OutboundThrottleRejectedException`) | abandon, or schedule after `RetryAfter`; never dead-letter |
| a 4xx that the dependency documents as permanent | dead-letter at once: no retry will fix the request |
| a 4xx that this dependency is known to return transiently | abandon — see [non-idempotent partners](transient-retries.md#when-a-partner-is-not-idempotent-and-fails-transiently) |
| the circuit is open | do not even receive: stop the consumer |

A marker interface on your exceptions (`IRetryableError`, say) keeps that decision in one place: retryable
errors abandon, everything else dead-letters.

**Count attempts across layers.** Three HTTP attempts × five deliveries × three scheduled retries is
45 calls for one message. That can be fine — spread over hours — but know the number, and make sure the
dependency can take it when *every* message does it at once.

**Do not retry inside orchestrations.** A workflow engine that persists every step (Durable Functions,
for example) replays the orchestration on every await. Put retries in the activity's HTTP pipeline and
in the broker, not in orchestration-level retry loops that multiply with each replay and keep the
instance alive for hours.

## Azure SDK clients retry on their own

The Azure SDK clients — Blob and Queue Storage, Key Vault, Service Bus, Cosmos DB and the rest — do not
go through this pipeline. They have their own retry policy, independent of `HttpClient`, Polly and
`AddHttpResilience`, and it is on by default:

| Client | Settings | Defaults |
|---|---|---|
| HTTP-based clients on `Azure.Core` (Storage, Key Vault, …) | `ClientOptions.Retry`: `Mode`, `MaxRetries`, `Delay`, `MaxDelay`, `NetworkTimeout` | exponential, 3 retries, 0.8 s base, 1 min cap, 100 s per try; retries 408, 429, 500, 502, 503, 504 and network errors, and honours `Retry-After` |
| Service Bus, Event Hubs (AMQP) | `ServiceBusRetryOptions` / `EventHubsRetryOptions`: the same, with `TryTimeout` per try | exponential, 3 retries, 60 s per try |
| Cosmos DB | `CosmosClientOptions.MaxRetryAttemptsOnRateLimitedRequests`, `MaxRetryWaitTimeOnRateLimitedRequests` | retries 429 only, up to 9 times within 30 s |

So they are a layer too, at the same time scale as the HTTP pipeline. Two rules:

**Do not stack an HTTP resilience handler on top.** An SDK client can be given an `HttpClient` as its
transport. Give it one from a factory with `AddHttpResilience` or `AddStandardResilienceHandler` (or one
that inherits a handler from `ConfigureHttpClientDefaults`) and every SDK retry runs a full HTTP pipeline:
three SDK retries × three HTTP retries is sixteen calls, and two policies wait for the same `Retry-After`.
Let the SDK own its retries; tune them with its options.

**Tune per workload, not once for everything.** The defaults suit an interactive call. A batch job or a
background filter that loads reference data before it processes anything has no caller waiting, but a
single storage hiccup fails the whole run. Give that one client a wider policy, and keep the default for
the rest:

```csharp
builder.Services.AddAzureClients(clients =>
{
    clients.UseCredential(new DefaultAzureCredential());

    // Every Azure client: the SDK's exponential retry, three retries.
    clients.ConfigureDefaults(o =>
    {
        o.Retry.Mode = RetryMode.Exponential;
        o.Retry.MaxRetries = 3;
    });

    // A batch filter that reads its reference list from storage before each run:
    // nobody waits for it, and a short outage must not fail the run.
    clients.AddBlobServiceClient(new Uri(builder.Configuration["ReferenceData:BlobServiceUri"]!))
        .WithName("reference-data")
        .ConfigureOptions(o =>
        {
            o.Retry.Mode = RetryMode.Exponential;
            o.Retry.Delay = TimeSpan.FromSeconds(2);
            o.Retry.MaxDelay = TimeSpan.FromSeconds(10);
            o.Retry.MaxRetries = 5;
            o.Retry.NetworkTimeout = TimeSpan.FromSeconds(30);
        });
});
```

Waits of about 2, 4, 8, 10 and 10 seconds ride out roughly half a minute of trouble. Count it like any
other layer: five retries with a 30-second network timeout can take minutes in the worst case, so keep
the client's total well inside the message lock or the job's own timeout, and let the broker or the
scheduler take over beyond that.

## Slow is the new down

A dependency that answers in 13 seconds instead of 300 milliseconds does not fail a single call, and
no retry triggers. But a worker pool sized for fast calls is soon entirely waiting on it, and messages
for every *other* dependency stop being processed.

Two defences, best together:

1. a tight [attempt timeout](timeouts.md#attempt-timeout), so a slow call becomes a failure the layers
   above can handle;
2. a [concurrency limit](rate-limit-rules.md#concurrency-with-a-queue-the-bulkhead) per dependency, so
   it can only ever occupy its own share of the workers. Partitioning the work per dependency — a
   session or a subscription per partner — achieves the same at the broker.

## Tests

Retry layers multiply in tests too. In test fixtures, set `MaxRetryAttempts = 0` (or `BaseDelay = 0`)
for the HTTP layer and a delivery count of 1 for the broker, unless retrying is the behaviour under test.
See [testing](testing.md#testing-your-own-code).
