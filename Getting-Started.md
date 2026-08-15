# Getting Started

This guide installs the published binding, initializes StoreKit, loads products, and handles the first purchase through the recommended managed API.

## Prerequisites

- A .NET 10 iOS application with the iOS workload installed.
- An iOS deployment target of 15.6 or later.
- StoreKit product identifiers configured in App Store Connect or an Xcode StoreKit Configuration file.
- A logging provider only if the application wants native StoreKit diagnostics. The package itself depends on `Microsoft.Extensions.Logging.Abstractions` and does not choose a provider.

## Install the package

From the application project directory:

```bash
dotnet add package AMDevIT.StoreKitWrapper
```

The current published package is available on [NuGet.org](https://www.nuget.org/packages/AMDevIT.StoreKitWrapper). Pin a version in applications that require reproducible restores.

## Create the client

Keep one client alive for the StoreKit portion of the application lifecycle. Subscribe to transaction updates before initialization so startup recovery events cannot be missed.

```csharp
using AMDevIT.StoreKitWrapper;
using Microsoft.Extensions.Logging;

public sealed class StoreService : IDisposable
{
    #region Fields

    private readonly StoreKitClient storeKitClient;

    #endregion

    #region .ctor

    public StoreService(ILogger<StoreKitClient> logger)
    {
        this.storeKitClient = new StoreKitClient(logger);
        this.storeKitClient.TransactionUpdated += this.OnTransactionUpdated;
    }

    #endregion

    #region Methods

    public async Task InitializeAsync(CancellationToken cancellationToken)
    {
        await this.storeKitClient.InitializeAsync(cancellationToken);
    }

    public void Dispose()
    {
        this.storeKitClient.TransactionUpdated -= this.OnTransactionUpdated;
        this.storeKitClient.Dispose();
    }

    #endregion

    #region Event handlers

    private void OnTransactionUpdated(object? sender,
                                      StoreKitTransactionUpdatedEventArgs eventArgs)
    {
        // Process verified updates using an idempotent, durable delivery workflow.
    }

    #endregion
}
```

`InitializeAsync` starts the persistent `Transaction.updates` listener. Complete initialization before loading products, purchasing, retrieving entitlements, synchronizing, or finishing transactions.

## Load products

```csharp
public async Task<IReadOnlyList<StoreKitProduct>> LoadProductsAsync(CancellationToken cancellationToken)
{
    string[] identifiers = [
        "com.example.premium",
        "com.example.subscription.monthly"
    ];

    return await this.storeKitClient.GetProductsAsync(identifiers,
                                                       cancellationToken);
}
```

Starting a valid request invalidates the previous native product catalog. StoreKit can return only a subset of the requested identifiers; this is a successful result, and missing products are logged as warnings.

## Purchase and deliver

A product must be loaded into the current catalog before it can be purchased.

```csharp
public async Task PurchaseAsync(CancellationToken cancellationToken)
{
    StoreKitPurchaseOutcome outcome;
    StoreKitTransaction? transaction;

    outcome = await this.storeKitClient.PurchaseAsync("com.example.premium",
                                                      cancellationToken: cancellationToken);
    transaction = outcome.Transaction;

    if (outcome.PurchaseResult != StoreKitPurchaseResult.Succeeded || transaction is null)
    {
        return;
    }

    if (transaction.VerificationStatus != StoreKitTransactionVerificationStatus.Verified)
    {
        return;
    }

    await DeliverAndPersistIdempotentlyAsync(transaction,
                                             cancellationToken);
    await this.storeKitClient.FinishTransactionAsync(transaction.Identifier,
                                                     cancellationToken);
}
```

The required order is:

1. Confirm `VerificationStatus == Verified`.
2. Persist the transaction identifier and deliver the content idempotently.
3. Finish the transaction only after durable delivery succeeds.

Never grant content merely because a transaction object exists. Unverified transactions are returned for diagnostics but are not finishable through the wrapper.

## Handle results and failures

- `Succeeded` supplies a transaction.
- `Pending` means approval or another external action is required.
- `Cancelled` is a normal customer outcome, not an exception.
- Native operation failures become `StoreKitWrapperException`.
- Caller cancellation becomes `OperationCanceledException`.

Continue with [Managed Client](Managed-Client), [Purchases and Transactions](Purchases-and-Transactions), and [Error Handling and Logging](Error-Handling-and-Logging).

