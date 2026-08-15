# Production Checklist

The project is currently a preview. Complete and record this checklist against the exact version and application integration before production use.

## Toolchain and artifacts

- [ ] Pin the .NET SDK and iOS workload versions.
- [ ] Build and test the native framework with the intended Xcode SDK.
- [ ] Run `scripts/verify-native-contract.sh` successfully.
- [ ] Run all native tests.
- [ ] Restore and build the .NET solution with no unexpected warnings.
- [ ] Pack and inspect the NuGet contents.
- [ ] Install the package in a clean consumer application.
- [ ] Verify device and simulator native slices.

## App Store configuration

- [ ] Confirm bundle identifier, capabilities, agreements, banking, tax, and product availability.
- [ ] Verify every product and subscription identifier.
- [ ] Confirm subscription groups, prices, localization, offers, and Family Sharing settings.
- [ ] Test the intended storefronts and account restrictions.

## Transaction correctness

- [ ] Subscribe to transaction updates before initialization.
- [ ] Initialize early and keep the client alive.
- [ ] Reject every unverified transaction.
- [ ] Persist transaction identifiers durably.
- [ ] Make content and entitlement delivery idempotent.
- [ ] Finish only after durable delivery succeeds.
- [ ] Recover unfinished transactions, especially consumables.
- [ ] Reconcile current entitlements without duplicating delivery.
- [ ] Handle refunds, revocations, subscription expiration, upgrades, and Family Sharing.
- [ ] Decide whether server-side JWS validation or App Store Server APIs are required.

## UX and lifecycle

- [ ] Treat pending and customer-cancelled purchases as normal outcomes.
- [ ] Expose App Store synchronization only behind an explicit Restore Purchases action.
- [ ] Dispatch callback-driven UI updates to the main thread.
- [ ] Handle backgrounding, app termination, and restart during purchase or delivery.
- [ ] Perform deterministic shutdown when the application lifecycle permits it.
- [ ] Guard StoreKit view controllers to iOS 17 and later.

## Cancellation and retries

- [ ] Do not assume cancellation dismisses App Store UI or rolls back system actions.
- [ ] Keep listener recovery active after a cancelled purchase wait.
- [ ] Reconcile transaction state after an ambiguous finish cancellation.
- [ ] Serialize same-category operations and prevent duplicate customer actions.
- [ ] Define retry policies for network and transient system errors.

## Observability and privacy

- [ ] Configure an application logging provider and appropriate filters.
- [ ] Record stable error codes, event IDs, environment, and application correlation IDs.
- [ ] Avoid logging JWS payloads, account tokens, or unnecessary personal data.
- [ ] Monitor delivery failures, verification failures, unfinished transactions, and restore outcomes.
- [ ] Provide support diagnostics without exposing secrets.

## Validation environments

- [ ] Pass deterministic StoreKit Configuration tests.
- [ ] Pass Sandbox tests using realistic account states.
- [ ] Validate on physical devices and supported iOS versions.
- [ ] Exercise production-safe smoke tests after release where permitted.

Do not mark the integration production-ready solely because the binding compiles. Native contract, packaging, consumer linking, runtime callbacks, StoreKit behavior, and the application's durable delivery logic all require evidence.

