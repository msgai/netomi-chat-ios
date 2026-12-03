---
title: Architecture
summary: Package layout of the Netomi iOS Chat SDK distribution - targets, how optional analytics and voice modules plug into the closed-source core.
owner: Netomi Mobile SDK Team
status: active
type: library
lastReviewed: 2026-05-20
---

# Architecture

This repository is the **Swift Package distribution** of the Netomi iOS Chat SDK. The chat engine itself is a prebuilt binary (`NetomiCore`); the Swift sources here are thin wrappers that expose it and wire in optional third-party dependencies. It is a single Swift package (`Package.swift`, name `NetomiChatSDK`, iOS 16+, swift-tools 5.9), not a multi-module repo with per-module READMEs.

## Targets and products

| Target | Kind / path | Public product | Role |
| --- | --- | --- | --- |
| `NetomiCore` | `binaryTarget`, `NetomiCore.xcframework.zip` from the GitHub release `v2.5.0` (URL + checksum in `Package.swift`) | no | Core SDK: `NetomiChat`, UI, networking. Lottie and AWS IoT are statically embedded with hidden symbols. |
| `Netomi` | `Sources/Netomi/Netomi.swift` | `Netomi` | Contains only `@_exported import NetomiCore`, so `import Netomi` exposes the whole public API. |
| `NetomiAnalytics` | `Sources/NetomiAnalytics/` | `NetomiAnalytics` | Optional Mixpanel analytics. Depends on `Netomi`, `NetomiCore`, `mixpanel-swift`. |
| `NetomiVoiceSTT` | `Sources/NetomiVoiceSTT/` | `NetomiVoiceSTT` | Optional speech-to-text via the Microsoft Speech SDK (`speech-sdk-spm`). |
| `NetomiVoiceSTTAutoActivator` | `Sources/NetomiVoiceSTTAutoActivator/NCWVoiceSTTAutoActivator.m` | no | Objective-C `+load` hook that activates voice STT on link. |

`Sources/NetomiInternal/` (Lottie renderer and loader facade) exists on disk but is **not** declared as a target in `Package.swift`.

## How the optional modules plug in

The core never links Mixpanel, Lottie or the Speech SDK; it reaches them through Objective-C selectors / runtime lookup.

- **Analytics:** the host app calls `NetomiAnalyticsSupport.enable()` (`NetomiAnalyticsSupport.swift`) before initializing `NetomiChat`. That calls `_NCWAnalyticsDependencyLoader.loadDependencies()`, which references `_NCWNetomiMixpanelAdapter`, an `NSObject` exposing `netomi_initializeWithToken:trackAutomaticEvents:`, `netomi_trackWithEvent:properties:`, `netomi_timeWithEvent:` and `netomi_flush` to the core. The adapter has `#if DEBUG` test hooks.
- **Voice:** no public API. Linking `NetomiVoiceSTT` runs the Objective-C `+load` in `NCWVoiceSTTAutoActivator.m`, which calls `NetomiVoiceSTT_activateOnLoad()` (`NCWVoiceSTTActivation.swift`). That registers `NCWAzureSTTService` via `NCWVoiceFactory.registerSTTProvider`, using the `@_spi(NetomiVoiceSTT)` boundary the core exposes only to this module. Objective-C is used because Swift cannot override `+load`, and a hand-placed init-section entry broke Release/LTO builds. `NCWAzureSTTService.swift` is the only file importing the Speech SDK.
- **Lottie:** `_NCWInternalLottieView` in `NetomiInternal` is driven by `netomi_*` selectors; the core never links Lottie types.

## Other files

- `Example/UIKIt`, `Example/SwiftUI`: sample apps (see [Getting started](getting-started.md#example-apps)).
- `NetomiChatSDK.podspec`: legacy CocoaPods spec (version `1.32.6`); CocoaPods is no longer supported.
- `Package.resolved`: pinned dependency versions.

## Topic guides

- [Integration guide](integration.md) (lifecycle API) and its topic guides: [UI theming](ui-theming.md), [Push notifications](push-notifications.md), [Events and authentication](events-and-auth.md), [Advanced](advanced.md), [Migration](migration.md).
