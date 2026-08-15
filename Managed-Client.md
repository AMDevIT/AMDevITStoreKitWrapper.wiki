# Managed Client

`StoreKitClient` is the recommended .NET API. It implements `IStoreKitClient`, owns the native manager, translates callbacks into tasks, and exposes persistent transaction-listener activity as an event.

## Construction and ownership

```csharp
StoreKitClient client = new(logger);
```

The `ILogger<StoreKitClient>` argument is optional. Keep the client alive while StoreKit callbacks are required. Dispose it when the application no longer needs StoreKit; disposal clears the native delegate, disposes native objects, and faults pending operations with `ObjectDisposedException`.

For deterministic shutdown, call `ShutdownAsync` before disposal when the application lifecycle provides an appropriate asynchronous stop phase.

## Operations

| Method | Result | Purpose |
| --- | --- | --- |
| `InitializeAsync` | `Task` | Initialize the manager and start transaction listening |
| `ShutdownAsync` | `Task` | Stop the listener and permanently shut down the manager |
| `GetProductsAsync` | `IReadOnlyList<StoreKitProduct>` | Replace and reload the product catalog |
| `GetCurrentEntitlementsAsync` | `IReadOnlyList<StoreKitTransaction>` | Reconstruct the current entitlement snapshot |
| `SyncAsync` | `Task` | Run explicit, user-initiated App Store synchronization |
| `GetUnfinishedTransactionsAsync` | `IReadOnlyList<StoreKitTransaction>` | Recover transactions that still need delivery or finishing |
| `PurchaseAsync` | `StoreKitPurchaseOutcome` | Start a programmatic purchase |
| `FinishTransactionAsync` | `Task` | Finish a retained verified transaction after delivery |

Each method accepts an optional `CancellationToken`. Initialization and shutdown callers share an already-active transition. A second active request in product, entitlement, sync, unfinished, purchase, or finish categories fails with the matching `StoreKitWrapperErrorCode`.

Unrelated operation categories may overlap unless the native state model defines a safety conflict. In particular, unfinished-transaction refresh and transaction finishing are mutually exclusive.

## Transaction updates

`TransactionUpdated` is independent of operation tasks. It reports startup unfinished transactions and transactions created or changed outside the current programmatic purchase path.

```csharp
private void OnTransactionUpdated(object? sender,
                                  StoreKitTransactionUpdatedEventArgs eventArgs)
{
    StoreKitTransaction transaction;

    transaction = eventArgs.Transaction;

    if (transaction.VerificationStatus != StoreKitTransactionVerificationStatus.Verified)
    {
        LogVerificationFailure(eventArgs.ErrorCode,
                               eventArgs.ErrorMessage);
        return;
    }

    QueueIdempotentDelivery(transaction);
}
```

The event is raised on the native callback thread. Dispatch explicitly to the main thread before touching UIKit.

## Purchase outcomes

`PurchaseAsync` returns normally for StoreKit's terminal purchase outcomes:

| `PurchaseResult` | Meaning |
| --- | --- |
| `Succeeded` | StoreKit produced a transaction; verify it before delivery |
| `Pending` | Approval or another external action is outstanding |
| `Cancelled` | The customer cancelled the purchase UI |
| `Failed` | A failure outcome was reported; native operation errors normally become exceptions |
| `Unknown` | A future StoreKit result is unknown to this wrapper version |

`StoreKitPurchaseOutcome.Transaction` is nullable because not every outcome contains a transaction.

## Exceptions

- `StoreKitWrapperException` contains the stable native `ErrorCode`.
- `OperationCanceledException` represents cancellation caused by the caller's token.
- `ArgumentNullException` and `ArgumentException` report invalid managed arguments.
- `ObjectDisposedException` reports use after disposal or disposal of pending operations.

A direct low-level native cancellation that was not caused by the caller's token remains a `StoreKitWrapperException` with `OperationCancelled`.

## Cancellation behavior

Token cancellation stops the managed wait immediately and requests cooperative cancellation of the matching Swift task. The internal completion source stays reserved until the native terminal callback drains, preventing an old callback from completing a new operation.

Cancellation cannot reliably undo App Store UI, a transaction already created by StoreKit, or a finish already accepted. Continue listening to `TransactionUpdated` and make delivery idempotent so late purchase completion remains safe.

## Recommended service lifecycle

1. Construct and subscribe to `TransactionUpdated`.
2. Call `InitializeAsync` early.
3. Load products and process recovery paths.
4. Keep the client alive while the app needs transaction updates.
5. Call `ShutdownAsync` during deterministic application shutdown.
6. Unsubscribe and dispose.

See [Purchases and Transactions](Purchases-and-Transactions) and [Lifecycle, Threading, and Cancellation](Lifecycle-Threading-and-Cancellation) for the full operational contract.

