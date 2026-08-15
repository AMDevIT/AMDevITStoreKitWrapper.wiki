# Architecture

The project deliberately separates StoreKit 2 from the .NET application with a narrow Objective-C-compatible boundary.

```text
.NET application
    |
    +-- StoreKitClient (tasks, cancellation tokens, events, managed logging)
    |       |
    |       +-- generated .NET for iOS binding
    |               |
    +---------------+-- StoreKitManager (Objective-C-compatible callbacks)
                            |
                            +-- Swift actors and task registry
                            +-- StoreKit 2 Product and Transaction APIs
                            +-- StoreKit SwiftUI merchandising views
```

## Repository layout

| Path | Purpose |
| --- | --- |
| `src/apple/StoreKitWrapper` | Native Swift framework, Xcode project, tests, build scripts, and generated binding input |
| `src/dotnet/AMDevIT.StoreKitWrapper` | .NET 10 for iOS binding, managed facade, packaged XCFramework, and solution |
| `scripts/verify-native-contract.sh` | Builds the native framework and validates its generated Objective-C header on macOS |
| `artifacts/packages` | Deterministic local NuGet output directory |

## Native layer

`StoreKitManager` exposes ordinary methods and completes asynchronous work through `StoreKitManagerDelegate`. Swift `Task`, actors, async sequences, `Product`, `Transaction`, and `VerificationResult` remain internal.

An actor-owned state machine coordinates lifecycle transitions and mutually exclusive operations. A private task store retains and cooperatively cancels the Swift tasks behind the callback API. Immutable Objective-C-compatible DTOs carry products, subscriptions, transactions, offers, verification data, and stable error codes across the boundary.

## Binding layer

The binding project targets `net10.0-ios` and packages `StoreKitWrapper.xcframework` as a `NativeReference`. `ApiDefinition.cs` defines classes, protocols, selectors, and DTO properties. `StructsAndEnums.cs` defines the Objective-C-compatible enums referenced during binding generation.

Native protocols generate both interfaces and subclassable model classes. The low-level `StoreKitManager` therefore remains usable directly from C# through a `StoreKitManagerDelegate` subclass.

## Managed facade

`StoreKitClient` is the recommended application-facing layer. It:

- owns the native manager and delegate bridge;
- converts terminal callbacks into `Task` results;
- keeps a distinct completion source for each operation category;
- maps native failures to `StoreKitWrapperException`;
- forwards `CancellationToken` requests to native cancellation selectors;
- publishes persistent listener updates through `TransactionUpdated`;
- optionally forwards native structured diagnostics to `ILogger<StoreKitClient>`.

Task continuations run asynchronously. Transaction events retain the native callback thread and require explicit dispatch when updating UI.

## Data ownership and transaction safety

The native layer retains verified transactions that can still be finished. Unverified transactions cross the boundary as diagnostic DTOs but their native values are not retained for finishing.

The wrapper does not deliver application content. The consumer owns verification policy, durable persistence, idempotent delivery, server coordination, entitlement storage, and the decision to call `FinishTransactionAsync`.

## Availability

The framework deployment target is iOS 15.6. The three StoreKit merchandising controllers use an iOS 17 availability contract, allowing the rest of the wrapper to retain the lower deployment target.

See [Lifecycle, Threading, and Cancellation](Lifecycle-Threading-and-Cancellation) for the state model and [Building and Packaging](Building-and-Packaging) for the artifact flow.

