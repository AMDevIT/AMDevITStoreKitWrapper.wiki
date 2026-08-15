# Purchases and Transactions

Correct transaction handling is the most important integration responsibility. Verification, durable delivery, and finishing are separate steps and must occur in that order.

## Start a programmatic purchase

Load the product first, then call:

```csharp
StoreKitPurchaseOutcome outcome;

outcome = await this.storeKitClient.PurchaseAsync("com.example.premium",
                                                  appAccountToken: accountToken,
                                                  quantity: 1,
                                                  cancellationToken: cancellationToken);
```

`appAccountToken` is an optional UUID string associated with the application's account. An invalid UUID, empty product identifier, missing catalog product, invalid quantity, or overlapping purchase produces a stable failure.

Only one purchase can run at a time. Quantities must be from 1 through 10, and values above one are accepted only for consumables.

## Interpret the outcome

- `Succeeded`: a transaction was produced. Continue only after checking verification.
- `Pending`: the purchase is awaiting approval or another external action. Do not grant content.
- `Cancelled`: the customer cancelled. This is a normal result with no wrapper error.
- `Failed`: the purchase failed.
- `Unknown`: the running OS returned a future result unknown to this wrapper version.

Cancellation thrown by StoreKit is distinct from a customer's `Cancelled` purchase result.

## Verify, deliver, finish

```csharp
private async Task ProcessTransactionAsync(StoreKitTransaction transaction,
                                           CancellationToken cancellationToken)
{
    if (transaction.VerificationStatus != StoreKitTransactionVerificationStatus.Verified)
    {
        RecordVerificationFailure(transaction);
        return;
    }

    await PersistAndDeliverIdempotentlyAsync(transaction,
                                             cancellationToken);
    await this.storeKitClient.FinishTransactionAsync(transaction.Identifier,
                                                     cancellationToken);
}
```

Delivery must be idempotent because the same logical transaction can be encountered again during startup recovery, listener updates, retries, or unfinished enumeration. Persist a stable transaction identifier before acknowledging delivery.

Finish only after the content or entitlement has been durably recorded. Finishing too early can prevent recovery after an application crash or backend failure.

## Verification data

Every `StoreKitTransaction` has:

- `VerificationStatus`
- `VerificationErrorCode`
- nullable `VerificationErrorMessage`
- raw `JsonRepresentation`
- `JwsRepresentation`
- Base64 `DeviceVerification`
- UUID-string `DeviceVerificationNonce`

Unverified transactions remain visible for diagnosis but do not grant content and cannot be finished through the wrapper. Only verified native transactions are retained internally as finishable.

## Transaction metadata

The DTO includes transaction and original identifiers, product and subscription identifiers, dates, price and currency, quantity, ownership, environment, storefront, purchase or renewal reason, revocation information, app-account token, and applied offer.

Some fields depend on OS availability. Applied-offer periods are populated only on iOS 18.4 and later; on earlier supported versions the rest of the offer can exist while `Period` is null.

## Persistent updates

Subscribe before initialization:

```csharp
this.storeKitClient.TransactionUpdated += this.OnTransactionUpdated;
await this.storeKitClient.InitializeAsync(cancellationToken);
```

Listener updates include unfinished startup transactions and transactions created or changed outside the app or on another device. They are not permanently deduplicated because an existing transaction can receive a meaningful update.

Purchases initiated by [StoreKit Views](StoreKit-Views) arrive through `TransactionUpdated`, not through the result of `PurchaseAsync`.

## Recovery after cancellation or interruption

Cancelling the managed purchase wait does not guarantee that StoreKit UI or transaction creation stops. Continue processing the listener and call `GetUnfinishedTransactionsAsync` during recovery. Idempotent delivery makes a late result safe.

Consumables do not appear in current entitlements. Use unfinished transactions and the persistent listener to recover undelivered consumables.

