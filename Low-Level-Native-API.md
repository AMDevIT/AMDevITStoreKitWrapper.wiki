# Low-Level Native API

The generated `StoreKitManager` binding exposes the native callback contract directly. Use it when application code needs explicit delegate ownership or native cancellation selectors. Most consumers should prefer [StoreKitClient](Managed-Client).

## Create the delegate

`StoreKitManagerDelegate` is a generated model class. Derive from it and override every required callback:

```csharp
public sealed class AppStoreKitDelegate : StoreKitManagerDelegate
{
    #region Properties

    public StoreKitManager? Manager { get; set; }

    #endregion

    #region Methods

    public override void InitializationCompletedWithErrorCode(StoreKitWrapperErrorCode errorCode,
                                                               string? errorMessage)
    {
    }

    public override void ShutdownCompletedWithErrorCode(StoreKitWrapperErrorCode errorCode,
                                                         string? errorMessage)
    {
    }

    public override void AvailableProductsCompletedWithResult(StoreKitProduct[] withResult,
                                                              StoreKitWrapperErrorCode errorCode,
                                                              string? errorMessage)
    {
    }

    public override void CurrentEntitlementsCompletedWithResult(StoreKitTransaction[] withResult,
                                                                StoreKitWrapperErrorCode errorCode,
                                                                string? errorMessage)
    {
    }

    public override void AppStoreSyncCompletedWithErrorCode(StoreKitWrapperErrorCode errorCode,
                                                            string? errorMessage)
    {
    }

    public override void UnfinishedTransactionsCompletedWithResult(StoreKitTransaction[] withResult,
                                                                   StoreKitWrapperErrorCode errorCode,
                                                                   string? errorMessage)
    {
    }

    public override void PurchaseCompletedWithResult(StoreKitTransaction? withResult,
                                                     StoreKitPurchaseResult purchaseResult,
                                                     StoreKitWrapperErrorCode errorCode,
                                                     string? errorMessage)
    {
    }

    public override void FinishTransactionCompletedWithTransactionIdentifier(ulong transactionIdentifier,
                                                                             StoreKitWrapperErrorCode errorCode,
                                                                             string? errorMessage)
    {
    }

    public override void TransactionUpdatedWithResult(StoreKitTransaction withResult,
                                                      StoreKitWrapperErrorCode errorCode,
                                                      string? errorMessage)
    {
    }

    #endregion
}
```

## Create the manager

Keep strong references to the manager and delegate:

```csharp
AppStoreKitDelegate storeKitDelegate = new();
StoreKitManager storeKitManager = new(logger: null,
                                      @delegate: storeKitDelegate);

storeKitDelegate.Manager = storeKitManager;
storeKitManager.Initialize();
```

Wait for `InitializationCompletedWithErrorCode` before invoking dependent operations. Callbacks are not dispatched to the main thread.

## Operation and callback map

| Manager method | Delegate callback |
| --- | --- |
| `Initialize()` | `InitializationCompletedWithErrorCode(...)` |
| `Shutdown()` | `ShutdownCompletedWithErrorCode(...)` |
| `GetProductsWithProductIdentifiers(...)` | `AvailableProductsCompletedWithResult(...)` |
| `GetCurrentEntitlements()` | `CurrentEntitlementsCompletedWithResult(...)` |
| `Sync()` | `AppStoreSyncCompletedWithErrorCode(...)` |
| `GetUnfinishedTransactions()` | `UnfinishedTransactionsCompletedWithResult(...)` |
| `PurchaseWithProductIdentifier(...)` | `PurchaseCompletedWithResult(...)` |
| `FinishTransactionWithTransactionIdentifier(...)` | `FinishTransactionCompletedWithTransactionIdentifier(...)` |

`TransactionUpdatedWithResult(...)` belongs to the persistent listener rather than a single operation.

Purchase overloads accept a product identifier, an optional application-account UUID string, and an optional quantity. Products must first be loaded into the native catalog. Quantities are limited to 1 through 10 and values above one apply only to consumables.

## Cancellation selectors

The manager exposes one cooperative cancellation method per category:

- `CancelInitialization()`
- `CancelShutdown()`
- `CancelProductsRequest()`
- `CancelCurrentEntitlementsRequest()`
- `CancelAppStoreSync()`
- `CancelUnfinishedTransactionsRequest()`
- `CancelPurchase()`
- `CancelTransactionFinish()`

Terminal completion still arrives through the original delegate callback. Do not start another operation in the same category until that callback drains.

## Logger protocol

Low-level consumers can derive from `StoreKitWrapperLogger` and implement `IsEnabledWithLogLevel` and `LogWithLogLevel`. The native logger receives severity, numeric event ID, optional event name, message, and optional `NSError`. The managed `StoreKitClient` instead accepts `ILogger<StoreKitClient>` and supplies its own private bridge.

## Ownership rules

The manager keeps strong native references to its delegate and logger, but application code should also keep explicit managed references for clarity and predictable lifetime. Call `Shutdown()` for deterministic listener termination, then dispose native objects when no callbacks remain necessary.

