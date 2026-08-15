# Entitlements and Restore

Current entitlements, unfinished transactions, persistent updates, and App Store synchronization solve different recovery problems. A robust integration uses each one for its intended purpose.

## Current entitlements

```csharp
IReadOnlyList<StoreKitTransaction> entitlements;

entitlements = await this.storeKitClient.GetCurrentEntitlementsAsync(cancellationToken);
```

Current entitlements represent the latest transactions that currently grant access. StoreKit excludes refunded and revoked products from this sequence. Consumables do not appear.

Starting a valid request immediately invalidates the previous native entitlement cache. Verified and unverified results are returned together for diagnosis, but only verified transactions enter the internal cache. If any result is unverified, the operation reports `TransactionVerificationFailed` while preserving the complete result at the native callback boundary.

Use this operation after initialization to reconstruct non-consumable and subscription access. Reconcile the snapshot with durable application state instead of treating it as an instruction to duplicate delivery.

## Unfinished transactions

```csharp
IReadOnlyList<StoreKitTransaction> unfinishedTransactions;

unfinishedTransactions = await this.storeKitClient.GetUnfinishedTransactionsAsync(cancellationToken);
```

This sequence recovers transactions that StoreKit still considers unfinished. It is essential for undelivered consumables and useful after interrupted delivery.

Verified transactions are retained before completion is reported and can immediately be passed to `FinishTransactionAsync`. Unverified transactions are diagnostic-only. The refresh is mutually exclusive with transaction finishing so enumeration cannot reintroduce a transaction that just finished.

During a refresh, verified purchase results and listener updates are preserved and merged into the final finishable collection. A cancelled refresh preserves concurrently received verified updates while discarding the invalidated snapshot.

## Restore Purchases

Expose synchronization only from an explicit user action:

```csharp
public async Task RestorePurchasesAsync(CancellationToken cancellationToken)
{
    await this.storeKitClient.SyncAsync(cancellationToken);
    await ReconcileEntitlementsAsync(cancellationToken);
}

private async Task ReconcileEntitlementsAsync(CancellationToken cancellationToken)
{
    IReadOnlyList<StoreKitTransaction> entitlements;

    entitlements = await this.storeKitClient.GetCurrentEntitlementsAsync(cancellationToken);
    await ApplyEntitlementSnapshotAsync(entitlements,
                                        cancellationToken);
}
```

`SyncAsync` maps to `AppStore.sync()`, which may display App Store authentication UI. Do not call it automatically at startup. Normal startup restoration uses current entitlements and listener recovery without prompting the customer.

Synchronization does not automatically refresh entitlements; the application decides when to request a new snapshot. Transaction updates remain active while synchronization runs.

## Recommended startup recovery

1. Subscribe to `TransactionUpdated`.
2. Initialize the client.
3. Retrieve current entitlements and reconcile access.
4. Retrieve unfinished transactions when the application needs explicit delivery recovery.
5. Verify, persist, deliver, and finish every recovered verified transaction idempotently.

## Recommended manual restore flow

1. The customer taps Restore Purchases.
2. Call `SyncAsync` and allow any system authentication UI.
3. Retrieve current entitlements.
4. Reconcile application state.
5. Report a useful result to the customer even when the valid snapshot is empty.

Do not use sync as a replacement for initialization, listener processing, or unfinished-transaction recovery.

