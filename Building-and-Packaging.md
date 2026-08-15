# Building and Packaging

The repository contains a native Xcode framework and a .NET 10 for iOS binding. Building the complete artifact chain requires macOS and Xcode; the existing .NET binding can also be restored and compiled where the appropriate .NET iOS workload supports it.

## Clone the source

```bash
git clone https://github.com/AMDevIT/AMDevITStoreKitWrapper.git
cd AMDevITStoreKitWrapper
```

## Build the .NET binding

From the solution directory:

```bash
cd src/dotnet/AMDevIT.StoreKitWrapper
dotnet restore
dotnet build
```

The solution is `AMDevIT.StoreKitWrapper.slnx` and the binding targets `net10.0-ios`. The project references `Microsoft.Extensions.Logging.Abstractions` and packages the XCFramework under `libs/StoreKitWrapper.xcframework`.

## Create a local NuGet package

From the repository root:

```bash
dotnet pack src/dotnet/AMDevIT.StoreKitWrapper/AMDevIT.StoreKitWrapper.slnx --configuration Release
```

Packages are written to `artifacts/packages`. The package includes:

- the managed binding assembly;
- generated XML documentation for IntelliSense;
- the native XCFramework;
- README, license, and package icon;
- NuGet metadata and symbols configuration.

Creating a package does not publish it. Publication requires an explicit authenticated `dotnet nuget push` and a new immutable version.

## Consume a local package

```bash
dotnet add package AMDevIT.StoreKitWrapper --version <version> --source ./artifacts/packages
```

Alternatively, add a direct project reference during repository development:

```xml
<ItemGroup>
    <ProjectReference Include="../AMDevITStoreKitWrapper/src/dotnet/AMDevIT.StoreKitWrapper/AMDevIT.StoreKitWrapper/AMDevIT.StoreKitWrapper.csproj" />
</ItemGroup>
```

Adjust the relative path for the local checkout layout.

## Native framework workflow

On macOS, the Apple project lives under `src/apple/StoreKitWrapper`. The repository provides scripts for XCFramework creation and Objective Sharpie extraction alongside the Xcode project.

The canonical contract check is:

```bash
bash scripts/verify-native-contract.sh
```

It builds the Release framework for a generic iOS Simulator destination without code signing, locates the installed `StoreKitWrapper-Swift.h`, verifies expected declarations, and rejects internal Swift implementation types.

When intentionally changing the native public surface:

1. update Swift declarations and tests;
2. run native contract verification on macOS;
3. regenerate the XCFramework;
4. regenerate or update binding definitions;
5. restore and build the .NET solution;
6. pack and inspect the NuGet package;
7. test a clean consumer application.

Do not regenerate binding input casually: generated changes can rename selectors or alter nullability and must be reviewed against the managed facade.

## Versioning

The package version is defined in `Directory.Build.props` and should remain aligned with the native framework marketing version. Update version-specific links, installation examples, package metadata, and release notes together.

