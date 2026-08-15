# AMDevIT StoreKit Wrapper

AMDevIT StoreKit Wrapper brings StoreKit 2 to .NET 10 for iOS through a native Swift framework and an Objective-C-compatible binding. Application code can use the task-based `StoreKitClient` facade or the directly bound callback API.

> [!IMPORTANT]
> The project is currently a preview. The .NET binding has been restored and built successfully, but final native compilation and real StoreKit runtime validation on macOS and iOS are still pending. Review the [production checklist](Production-Checklist) before shipping.

## What the wrapper provides

- Product and subscription metadata.
- Programmatic purchases with pending, cancelled, successful, and failed outcomes.
- StoreKit transaction verification information.
- Current-entitlement and unfinished-transaction retrieval.
- A persistent transaction-update listener.
- Explicit transaction finishing after durable content delivery.
- User-initiated App Store synchronization for Restore Purchases.
- Cooperative cancellation for every asynchronous operation.
- Structured integration with `Microsoft.Extensions.Logging`.
- StoreKit merchandising view controllers for iOS 17 and later.

## Start here

1. Follow [Getting Started](Getting-Started) to install the NuGet package and initialize `StoreKitClient`.
2. Read [Purchases and Transactions](Purchases-and-Transactions) before implementing content delivery.
3. Use [Entitlements and Restore](Entitlements-and-Restore) to reconstruct access and offer a Restore Purchases action.
4. Check [Lifecycle, Threading, and Cancellation](Lifecycle-Threading-and-Cancellation) for operational guarantees.
5. Complete the [Production Checklist](Production-Checklist) before release.

## Choose an API layer

| Layer | Best for | Programming model |
| --- | --- | --- |
| [`StoreKitClient`](Managed-Client) | Most .NET applications | `Task`, `CancellationToken`, events, and managed exceptions |
| [`StoreKitManager`](Low-Level-Native-API) | Direct control over the native contract | Delegate callbacks and explicit cancellation methods |
| [StoreKit view controllers](StoreKit-Views) | Native App Store merchandising UI | UIKit controllers backed internally by StoreKit SwiftUI views |

The managed facade owns a native manager and translates its callbacks into independent tasks. The low-level API remains available for consumers that need the exact Objective-C-compatible contract.

## Requirements

- .NET 10 SDK with the iOS workload.
- iOS 15.6 or later.
- iOS 17 or later for StoreKit merchandising view controllers.
- macOS with a compatible Xcode installation for native builds and iOS deployment.
- Products configured in App Store Connect or an Xcode StoreKit Configuration file.

## Project resources

- [NuGet package](https://www.nuget.org/packages/AMDevIT.StoreKitWrapper)
- [Source repository](https://github.com/AMDevIT/AMDevITStoreKitWrapper)
- [Architecture](Architecture)
- [API Reference](API-Reference)
- [Building and Packaging](Building-and-Packaging)
- [Testing and Verification](Testing-and-Verification)
- [Troubleshooting](Troubleshooting)
- [Apache License 2.0](https://github.com/AMDevIT/AMDevITStoreKitWrapper/blob/main/LICENSE)
