# StoreKit Views

On iOS 17 and later, the wrapper exposes concrete UIKit controllers backed internally by StoreKit SwiftUI merchandising views.

| Controller | Native view | Input |
| --- | --- | --- |
| `StoreKitProductViewController` | `ProductView` | One product identifier |
| `StoreKitProductsViewController` | `StoreView` | Multiple product identifiers |
| `StoreKitSubscriptionsViewController` | `SubscriptionStoreView` | One subscription-group identifier |

SwiftUI generics, `UIHostingController`, closures, and native `Product` values remain internal to the framework.

## Present one product

```csharp
StoreKitProductViewController productController;

productController = new StoreKitProductViewController("com.example.premium");
this.PresentViewController(productController,
                           animated: true,
                           completionHandler: null);
```

## Present several products

```csharp
StoreKitProductsViewController productsController;

productsController = new StoreKitProductsViewController([
    "com.example.premium",
    "com.example.subscription.monthly"
]);
```

## Present a subscription group

```csharp
StoreKitSubscriptionsViewController subscriptionsController;

subscriptionsController = new StoreKitSubscriptionsViewController("YOUR_SUBSCRIPTION_GROUP_ID");
```

The application owns modal presentation, navigation, parent containment, and external Auto Layout constraints. The controller internally installs exactly one full-edge hosted child view.

## Transaction behavior

Initialize the StoreKit manager before presenting a controller if the application expects completed transactions through the wrapper:

```csharp
this.storeKitClient.TransactionUpdated += this.OnTransactionUpdated;
await this.storeKitClient.InitializeAsync(cancellationToken);
```

Purchases initiated by these StoreKit views do not call the wrapper's programmatic `PurchaseAsync` operation. Their transactions arrive through the persistent `TransactionUpdated` event or low-level `TransactionUpdatedWithResult(...)` callback. The same verification, idempotent delivery, and explicit finishing rules apply.

## Availability

The framework as a whole supports iOS 15.6 and later, but these controller types carry an iOS 17 availability attribute. Guard their construction on applications that also run on iOS 15 or 16.

```csharp
if (OperatingSystem.IsIOSVersionAtLeast(17))
{
    StoreKitProductViewController controller;

    controller = new StoreKitProductViewController("com.example.premium");
    this.PresentViewController(controller,
                               animated: true,
                               completionHandler: null);
}
```

## Current scope

The wrapper does not currently expose `SubscriptionOfferView`, the manage-subscriptions sheet, refund requests, programmatic win-back offers, promotional-offer signing, or server-side JWS validation. Add those flows separately when their availability and backend requirements are satisfied.

