# API Reference

This page is a compact map of the public .NET surface. The NuGet package also includes generated XML documentation for IDE IntelliSense.

## Managed facade

### `IStoreKitClient`

| Member | Description |
| --- | --- |
| `TransactionUpdated` | Persistent verified or diagnostic unverified transaction updates |
| `InitializeAsync(CancellationToken)` | Initialize and start transaction listening |
| `ShutdownAsync(CancellationToken)` | Stop listening and permanently shut down |
| `GetProductsAsync(IEnumerable<string>, CancellationToken)` | Replace and retrieve the product catalog |
| `GetCurrentEntitlementsAsync(CancellationToken)` | Retrieve the current entitlement snapshot |
| `SyncAsync(CancellationToken)` | Explicitly synchronize with the App Store |
| `GetUnfinishedTransactionsAsync(CancellationToken)` | Retrieve unfinished transactions |
| `PurchaseAsync(string, string?, int, CancellationToken)` | Purchase a loaded product |
| `FinishTransactionAsync(ulong, CancellationToken)` | Finish a retained verified transaction |

`StoreKitClient` is the concrete implementation. `StoreKitPurchaseOutcome` exposes `PurchaseResult` and nullable `Transaction`. `StoreKitTransactionUpdatedEventArgs` exposes `Transaction`, `ErrorCode`, and nullable `ErrorMessage`. `StoreKitWrapperException` exposes `ErrorCode`.

## Low-level manager

### `StoreKitManager`

| Category | Members |
| --- | --- |
| Ownership | `Delegate`, `WeakDelegate`, constructor with optional logger and delegate |
| Lifecycle | `Initialize`, `Shutdown` |
| Catalog | `GetProductsWithProductIdentifiers` |
| Entitlements | `GetCurrentEntitlements` |
| Restore | `Sync` |
| Recovery | `GetUnfinishedTransactions` |
| Purchase | Three `PurchaseWithProductIdentifier` overloads |
| Finish | `FinishTransactionWithTransactionIdentifier` |
| Cancellation | One `Cancel...` method for each operation category |

### `StoreKitManagerDelegate`

| Callback | Purpose |
| --- | --- |
| `InitializationCompletedWithErrorCode` | Initialization terminal result |
| `ShutdownCompletedWithErrorCode` | Shutdown terminal result |
| `AvailableProductsCompletedWithResult` | Product request result |
| `CurrentEntitlementsCompletedWithResult` | Entitlement snapshot result |
| `AppStoreSyncCompletedWithErrorCode` | Synchronization terminal result |
| `UnfinishedTransactionsCompletedWithResult` | Unfinished transaction result |
| `PurchaseCompletedWithResult` | Programmatic purchase result |
| `FinishTransactionCompletedWithTransactionIdentifier` | Finish terminal result |
| `TransactionUpdatedWithResult` | Persistent listener update |

## Product models

### `StoreKitProduct`

`Identifier`, `ProductType`, `ProductTypeDisplayName`, `DisplayName`, `DisplayDescription`, `DisplayPrice`, `Price`, `CurrencyCode`, `LocaleIdentifier`, `IsFamilyShareable`, nullable `SubscriptionInfo`, and `JsonRepresentation`.

### `StoreKitSubscriptionInfo`

`SubscriptionGroupIdentifier`, `GroupDisplayName`, `SubscriptionPeriod`, `IsEligibleForIntroductoryOffer`, nullable `IntroductoryOffer`, `PromotionalOffers`, and `WinBackOffers`.

### `StoreKitSubscriptionOffer`

Nullable `Identifier`, `OfferType`, `OfferTypeDisplayName`, `DisplayPrice`, `Price`, `CurrencyCode`, `LocaleIdentifier`, `PaymentMode`, `PaymentModeDisplayName`, `Period`, and `PeriodCount`.

### `StoreKitSubscriptionPeriod`

`Value`, `Unit`, and `UnitDisplayName`.

## Transaction models

### `StoreKitTransaction`

| Group | Properties |
| --- | --- |
| Identity | `Identifier`, `OriginalIdentifier`, nullable `WebOrderLineItemIdentifier` |
| Product | `AppBundleIdentifier`, `ProductIdentifier`, `ProductType`, nullable `SubscriptionGroupIdentifier` |
| Dates | `PurchaseDate`, `OriginalPurchaseDate`, nullable `ExpirationDate`, `SignedDate` |
| Commerce | nullable `Price`, nullable `CurrencyCode`, `PurchasedQuantity`, `IsUpgraded` |
| Origin | `OwnershipType`, `Environment`, nullable `StorefrontIdentifier`, `StorefrontCountryCode`, `Reason` |
| Revocation | nullable `RevocationDate`, `RevocationReason` |
| Account/offer | nullable `AppAccountToken`, nullable `Offer` |
| Signed data | `JsonRepresentation`, `JwsRepresentation`, `DeviceVerification`, `DeviceVerificationNonce` |
| Verification | `VerificationStatus`, `VerificationErrorCode`, nullable `VerificationErrorMessage` |

### `StoreKitTransactionOffer`

Nullable `Identifier`, `OfferType`, `PaymentMode`, and nullable `Period`.

## View controllers

- `StoreKitProductViewController(string productIdentifier)` — iOS 17+.
- `StoreKitProductsViewController(string[] productIdentifiers)` — iOS 17+.
- `StoreKitSubscriptionsViewController(string subscriptionGroupIdentifier)` — iOS 17+.

## Core enums

| Enum | Values |
| --- | --- |
| `StoreKitProductType` | `Unknown`, `Consumable`, `NonConsumable`, `NonRenewableSubscription`, `AutoRenewableSubscription` |
| `StoreKitPurchaseResult` | `Unknown`, `Succeeded`, `Pending`, `Cancelled`, `Failed` |
| `StoreKitSubscriptionPeriodUnit` | `Unknown`, `Day`, `Week`, `Month`, `Year` |
| `StoreKitSubscriptionOfferType` | `Unknown`, `Introductory`, `Promotional`, `WinBack` |
| `StoreKitSubscriptionOfferPaymentMode` | `Unknown`, `FreeTrial`, `PayAsYouGo`, `PayUpFront` |
| `StoreKitTransactionVerificationStatus` | `Unverified`, `Verified` |
| `StoreKitTransactionVerificationErrorCode` | `None`, certificate/device/encoding/signature/property failures, `RevokedCertificate`, `Unknown` |
| `StoreKitTransactionEnvironment` | `Unknown`, `Xcode`, `Sandbox`, `Production` |
| `StoreKitTransactionOwnershipType` | `Unknown`, `Purchased`, `FamilyShared` |
| `StoreKitTransactionReason` | `Unknown`, `Purchase`, `Renewal` |
| `StoreKitTransactionRevocationReason` | `None`, `DeveloperIssue`, `Other`, `Unknown` |
| `StoreKitTransactionOfferType` | `Unknown`, `Introductory`, `Promotional`, `Code`, `WinBack` |
| `StoreKitTransactionOfferPaymentMode` | `Unknown`, `FreeTrial`, `PayAsYouGo`, `PayUpFront`, `OneTime` |
| `StoreKitWrapperLogLevel` | `Trace`, `Debug`, `Information`, `Warning`, `Error`, `Critical`, `None` |

## Error codes

`StoreKitWrapperErrorCode` contains:

- General: `None`, `Unknown`, `InvalidArgument`, `OperationCancelled`.
- Lifecycle: `ManagerNotInitialized`, `ManagerShutdown`.
- StoreKit: `StoreKitNetworkError`, `StoreKitSystemError`, `StoreKitNotAvailableInStorefront`, `StoreKitNotEntitled`, `StoreKitUnknown`, `StoreKitUnsupported`.
- Catalog: `ProductsRequestInProgress`, `ProductsRequestFailed`.
- Purchase: `ProductNotFound`, `PurchaseInProgress`, `PurchaseFailed`, `TransactionVerificationFailed`, `PurchaseProductUnavailable`, `PurchaseNotAllowed`, `PurchaseInvalidQuantity`, the offer-related codes, and `PurchasePaymentMethodBindingConfigurationRequired`.
- Finish: `TransactionNotFound`, `TransactionFinishInProgress`.
- Entitlements: `CurrentEntitlementsRequestInProgress`.
- Synchronization: `AppStoreSyncInProgress`, `AppStoreSyncFailed`.
- Recovery: `UnfinishedTransactionsRequestInProgress`.

See [Error Handling and Logging](Error-Handling-and-Logging) for handling guidance and [Low-Level Native API](Low-Level-Native-API) for callback signatures.

