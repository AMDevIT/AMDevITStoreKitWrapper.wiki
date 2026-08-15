# Error Handling and Logging

The wrapper exposes stable error codes at both API layers and can forward native structured diagnostics into Microsoft logging.

## Managed exceptions

Native operation failures become `StoreKitWrapperException`:

```csharp
try
{
    await this.storeKitClient.SyncAsync(cancellationToken);
}
catch (StoreKitWrapperException exception) when (
    exception.ErrorCode == StoreKitWrapperErrorCode.StoreKitNetworkError)
{
    ShowRetryMessage();
}
catch (OperationCanceledException)
{
    // The caller cancelled the wait.
}
```

The exception exposes `ErrorCode` and uses the native diagnostic text as its message when available.

At the low-level API, inspect `errorCode` and `errorMessage` in every completion callback. `None` means success.

## Error-code groups

| Range/category | Examples | Application response |
| --- | --- | --- |
| General | `Unknown`, `InvalidArgument`, `OperationCancelled` | Validate inputs or treat cancellation as non-fatal |
| Lifecycle | `ManagerNotInitialized`, `ManagerShutdown` | Correct client lifetime and call order |
| StoreKit | network, system, storefront, entitlement, unsupported | Retry selectively or explain account/storefront conditions |
| Product catalog | request in progress or failed | Prevent duplicate refreshes and offer retry |
| Purchase | product missing, in progress, disallowed, invalid quantity or offer | Correct request or show an actionable customer message |
| Transaction | verification failed, not found, finish in progress | Reject unverified content and reconcile delivery state |
| Entitlements/sync/unfinished | category-specific in-progress and sync failure codes | Serialize the relevant action |

Do not branch on diagnostic message text. Use `StoreKitWrapperErrorCode`, and retain the message for logs and support information.

## Purchase cancellation versus operation cancellation

`StoreKitPurchaseResult.Cancelled` is a normal customer outcome returned by `PurchaseAsync`. `OperationCanceledException` means the caller's token cancelled its wait. A direct native cancellation not linked to that token is surfaced as `StoreKitWrapperException` with `OperationCancelled`.

## Transaction verification failures

An unverified transaction carries `VerificationStatus.Unverified`, a normalized verification error code, and an optional message. It may appear in operation results or listener events for diagnostics. Never grant content or attempt to finish it.

## Microsoft logging

Pass an optional typed logger to `StoreKitClient`:

```csharp
public StoreService(ILogger<StoreKitClient> logger)
{
    this.storeKitClient = new StoreKitClient(logger);
}
```

The private bridge maps every native severity to `Microsoft.Extensions.Logging.LogLevel`, preserves numeric and named `EventId`, and converts native errors to `Foundation.NSErrorException`. It checks `ILogger.IsEnabled` before forwarding.

The package references only `Microsoft.Extensions.Logging.Abstractions` version 10.0.0. Configure console, Apple unified logging, telemetry, or another provider in the consuming application.

## Low-level logger

Direct `StoreKitManager` consumers can implement the generated `StoreKitWrapperLogger` model:

```csharp
public sealed class NativeStoreKitLogger : StoreKitWrapperLogger
{
    #region Methods

    public override bool IsEnabledWithLogLevel(StoreKitWrapperLogLevel logLevel)
    {
        return logLevel >= StoreKitWrapperLogLevel.Warning;
    }

    public override void LogWithLogLevel(StoreKitWrapperLogLevel logLevel,
                                         nint eventId,
                                         string? eventName,
                                         string message,
                                         Foundation.NSError? error)
    {
        Console.WriteLine($"[{logLevel}] {eventId} {eventName}: {message} {error}");
    }

    #endregion
}
```

Logger callbacks are not dispatched to the main thread. Avoid blocking them and do not expose sensitive customer or transaction data in production logs.

