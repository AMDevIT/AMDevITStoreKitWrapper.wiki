# Contributing

Contributions should preserve the narrow Objective-C-compatible boundary and the transaction-safety guarantees described throughout this wiki.

## Before changing code

1. Read `AGENTS.md` and every Markdown file under `.agents`.
2. Inspect the current repository and preserve unrelated user changes.
3. Analyze the requested change and agree on scope before implementation.
4. Prefer small changes consistent with the existing native, binding, and managed layers.

## Coding conventions

- Write code comments and public documentation in English.
- Follow the repository's required C# member order and region names.
- Prefer explicit C# types over `var` and use `this` for instance members.
- Follow the repository's Swift `// MARK: -` organization and instance-member access conventions.
- Use four spaces per indentation level.
- Keep the first argument on the same line as every method or constructor call and align subsequent arguments with it.

See the repository `AGENTS.md` for the complete and authoritative conventions.

## Native API changes

Any public Swift change can affect Objective-C selector generation and the .NET binding. Keep actors, tasks, async sequences, SwiftUI generic types, `Product`, `Transaction`, and `VerificationResult` internal.

For an intentional public change:

1. update Swift API documentation and deterministic tests;
2. build on macOS and inspect the generated Objective-C header;
3. run `scripts/verify-native-contract.sh`;
4. update the binding definitions and public XML documentation;
5. update the managed facade when appropriate;
6. verify package and clean-consumer behavior;
7. update README, wiki, and `.agents` context.

## Verification

Run relevant checks after each change when the environment permits. Native compilation and tests require macOS/Xcode. The .NET solution uses:

```bash
cd src/dotnet/AMDevIT.StoreKitWrapper
dotnet restore
dotnet build
```

Repository workflow requires explicit approval before spending resources on restore or build. If a check cannot run, document the reason and avoid claiming it passed.

## Pull requests

Keep changes focused and describe:

- the objective and public behavior;
- compatibility and availability decisions;
- affected native, binding, managed, documentation, and package files;
- commands and test results;
- unverified environments and remaining risks;
- migration guidance for any breaking API change.

Security-sensitive transaction logic should include explicit evidence for verification, idempotent delivery, recovery, and finish ordering.

