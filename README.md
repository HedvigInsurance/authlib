# authlib (deprecated, archived)

> [!WARNING]
> This repository is no longer used and is archived. Nothing here is built, released or consumed by any Hedvig app. Do not add it as a dependency.

The last release was `1.4.3` on 2024-10-31.

## Where the code lives now

The auth code moved into the Android repository in mid-2025, where it is a regular Kotlin Multiplatform module:

- Source: [`app/authlib`](https://github.com/HedvigInsurance/android/tree/develop/app/authlib) in [HedvigInsurance/android](https://github.com/HedvigInsurance/android). The module kept the `authlib` name, but it has nothing to do with this repository.
- Android consumes it like any other module in that codebase.
- iOS consumes it through the [`app/umbrella`](https://github.com/HedvigInsurance/android/tree/develop/app/umbrella) module, which packages selected modules into the `HedvigShared` framework. CI publishes that framework to [HedvigInsurance/umbrella](https://github.com/HedvigInsurance/umbrella), the Swift package the iOS app depends on.

## Why this repository existed

When authlib was created, the Android repository could not hold Kotlin Multiplatform code next to the Android app, so the shared auth client lived here and was published separately: a Maven artifact (`com.hedvig.authlib:authlib`) for Android and an XCFramework for iOS. Once the Android repository supported multiplatform modules, keeping a separate repository only made it harder to keep the code current, so it was folded in.
