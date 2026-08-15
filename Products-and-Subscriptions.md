# Products and Subscriptions

Product retrieval loads StoreKit metadata into the native catalog and returns immutable binding-friendly DTOs.

## Request products

```csharp
IReadOnlyList<StoreKitProduct> products;

products = await this.storeKitClient.GetProductsAsync([
    "com.example.coins.100",
    "com.example.premium",
    "com.example.subscription.monthly"
], cancellationToken);
```

The request requires an initialized manager. Empty identifiers are invalid, duplicates are removed, and a valid request immediately invalidates the previous catalog. Only one product request can run at a time.

StoreKit may return a subset of identifiers. The wrapper treats that as success and logs a warning for missing products. Compare returned `Identifier` values with the requested set when the application requires a complete catalog.

## Product metadata

`StoreKitProduct` exposes:

- `Identifier`
- `ProductType` and localized `ProductTypeDisplayName`
- `DisplayName` and `DisplayDescription`
- localized `DisplayPrice` and numeric `Price`
- `CurrencyCode` and `LocaleIdentifier`
- `IsFamilyShareable`
- nullable `SubscriptionInfo`
- raw UTF-8 `JsonRepresentation`

Use `DisplayPrice` for customer-facing UI. Do not assemble prices manually from `Price` and `CurrencyCode`, because StoreKit supplies the localized representation.

## Product types

`StoreKitProductType` distinguishes consumables, non-consumables, non-renewing subscriptions, and auto-renewing subscriptions. `Unknown` preserves forward compatibility with future StoreKit categories.

Quantities greater than one are supported only for consumables and must remain in StoreKit's range of 1 through 10.

## Subscription metadata

For a subscription product, `SubscriptionInfo` provides:

- `SubscriptionGroupIdentifier`
- localized `GroupDisplayName`
- `SubscriptionPeriod`
- `IsEligibleForIntroductoryOffer`
- nullable `IntroductoryOffer`
- `PromotionalOffers`
- `WinBackOffers`

`StoreKitSubscriptionPeriod` contains `Value`, `Unit`, and localized `UnitDisplayName`. Units are day, week, month, year, or unknown.

Each `StoreKitSubscriptionOffer` contains its identifier, offer type, localized price, numeric price, currency, locale, payment mode, period, and period count. Win-back offers are populated on iOS 18 and later; earlier supported systems return an empty collection.

## Catalog lifetime

The native catalog is replaced by every valid product refresh. A purchase resolves its identifier against this current catalog, so reload products after storefront or account changes when appropriate.

Failed and cancelled valid refreshes leave the invalidated catalog empty. An invalid request is rejected before invalidation.

## UI guidance

Application-owned UI can render these DTOs. On iOS 17 and later, [StoreKit Views](StoreKit-Views) can display Apple's native product and subscription merchandising instead. Purchases initiated by those controllers follow the persistent transaction-listener path.

