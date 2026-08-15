# Troubleshooting

## `ManagerNotInitialized`

Complete `InitializeAsync` or wait for `InitializationCompletedWithErrorCode` before requesting products, entitlements, sync, unfinished transactions, purchases, or finishes. Keep the manager instance alive.

## `ManagerShutdown`

Shutdown is permanent for that instance. Create and initialize a new client or manager if StoreKit must be used again.

## `ProductNotFound`

The product must exist in the current native catalog. Load it with `GetProductsAsync`, confirm the returned identifiers, and verify App Store Connect or StoreKit Configuration data. A failed or cancelled valid refresh leaves the catalog empty.

## Only some products are returned

StoreKit may return a successful subset. Check identifiers, product availability, agreements, storefront eligibility, bundle association, and configuration-file selection. Native logging reports missing identifiers as warnings.

## An operation reports `...InProgress`

Only one operation in that category can run at a time. Disable duplicate UI actions and await the terminal result. After managed cancellation, the native callback still needs to drain before the category is reusable.

## A cancelled purchase still completes

Cancellation is cooperative and cannot undo App Store UI or a transaction already created. Process `TransactionUpdated`, recover unfinished transactions, and keep delivery idempotent.

## A transaction cannot be finished

Only verified transactions retained by a purchase, listener update, or unfinished refresh are finishable. Confirm the identifier, verification state, and that no unfinished refresh or finish is active. Do not finish before durable delivery.

## Consumables are missing from current entitlements

This is expected StoreKit behavior. Recover undelivered consumables through the persistent listener and `GetUnfinishedTransactionsAsync`.

## Restore Purchases shows authentication UI

`SyncAsync` maps to `AppStore.sync()` and may prompt the customer. Invoke it only from an explicit Restore Purchases action. Use current entitlements for routine startup reconstruction.

## UI updates fail or behave inconsistently

Callbacks and `TransactionUpdated` are not dispatched to the main thread. Use the application's main-thread dispatcher before touching UIKit.

## StoreKit view controllers are unavailable

They require iOS 17 or later even though the rest of the framework supports iOS 15.6. Add an OS-version guard and provide an application-owned fallback UI.

## Logging produces no output

The package provides logging abstractions, not a provider. Register and configure a provider in the application, pass `ILogger<StoreKitClient>` to the constructor, and ensure the relevant log levels are enabled.

## Native linking or selector errors

Confirm that the packaged XCFramework matches `ApiDefinition.cs`, contains the required device/simulator slice, and was generated with a compatible Xcode toolchain. Run `scripts/verify-native-contract.sh`, regenerate binding definitions when the native surface intentionally changes, then restore and rebuild.

## The package restores but IntelliSense is missing

Inspect the `.nupkg` for the XML documentation file beside the assembly in the target-framework `lib` directory. Clear stale NuGet caches only after confirming the package contents and version.

## Collecting a useful issue report

Include:

- wrapper and NuGet version;
- .NET SDK and iOS workload versions;
- Xcode, macOS, and iOS versions;
- simulator or device architecture;
- StoreKit Configuration, Sandbox, or Production environment;
- operation and stable error code;
- minimal reproduction and sanitized logs;
- whether the problem reproduces with the low-level API.

Never attach secrets, full JWS payloads, account tokens, or customer data.

