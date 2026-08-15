# Testing and Verification

Verification spans native state logic, the generated Objective-C contract, the .NET binding, NuGet packaging, and real StoreKit behavior.

## Current recorded status

- The .NET 10 for iOS binding has been restored and built successfully with zero warnings and errors in the recorded project verification.
- Generated binding sources were inspected for protocol interfaces and model classes.
- Static API documentation and source-surface checks have passed.
- Native deterministic tests exist but have not been executed in the current Windows-side verification history.
- Native compilation, generated-header execution, and real iOS StoreKit behavior remain pending on macOS/iOS.

Treat these statements as repository history, not as a substitute for validating the exact commit and toolchain used for a release.

## Native deterministic tests

The Xcode test target covers:

- manager lifecycle and operation-exclusion rules;
- retry and cancellation state recovery;
- task-store cancellation delivery;
- stable error translation;
- logger filtering and structured forwarding;
- enum raw values and representative DTO construction;
- StoreKit view-controller identifiers and child containment.

Run the `StoreKitWrapperTests` target on macOS with the intended Xcode version.

## Generated Objective-C contract

```bash
bash scripts/verify-native-contract.sh
```

This check builds the actual framework and inspects the installed generated header. It verifies managers, protocols, DTOs, enums, selectors, cancellation operations, and view controllers while ensuring actors, tasks, SwiftUI generics, and native StoreKit types do not leak into the binding boundary.

## .NET binding checks

```bash
cd src/dotnet/AMDevIT.StoreKitWrapper
dotnet restore
dotnet build
```

Inspect warnings, generated protocol models, selector names, nullability, XCFramework inclusion, and XML documentation output. A successful compile does not prove native linking or runtime callback behavior.

## Package checks

After packing, inspect the `.nupkg` and verify:

- the binding assembly and XML documentation are in the expected target-framework location;
- native device and simulator slices are present;
- README, license, icon, repository metadata, and dependency versions are correct;
- a clean consumer can restore the package without a repository project reference.

## StoreKit integration matrix

Use an Xcode StoreKit Configuration, Sandbox accounts, and device testing as appropriate. Cover at least:

- consumable and non-consumable purchases;
- auto-renewable and non-renewing subscriptions;
- pending and customer-cancelled outcomes;
- verification rejection paths;
- interrupted delivery followed by unfinished recovery;
- startup current-entitlement reconstruction;
- external or cross-device transaction updates;
- explicit Restore Purchases and authentication cancellation;
- purchase and finish cancellation races;
- iOS 17 StoreKit view-controller purchases;
- storefront, network, and account restrictions;
- app restart and deterministic shutdown.

## Release evidence

Record the .NET SDK, workload, Xcode and iOS versions, commands, results, package hash, test devices, StoreKit environment, and unresolved issues for every release candidate. See [Production Checklist](Production-Checklist).

