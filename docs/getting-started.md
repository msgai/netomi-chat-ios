---
title: Getting started
summary: Install the Netomi iOS Chat SDK via Swift Package Manager, initialise and launch it, and run the example apps.
owner: Netomi Mobile SDK Team
status: active
type: library
lastReviewed: 2026-05-01
---

# Getting started

[← Back to README](../README.md)

## Prerequisites

- iOS 16+ deployment target (`Package.swift`: `.iOS(.v16)`), Xcode 26+
- UIKit or SwiftUI
- Swift Package Manager. Manual framework integration is not supported; CocoaPods is no longer supported (see [below](#migrating-from-cocoapods-to-swift-package-manager)).
- Bot credentials from Netomi: `botRefId` and environment
- For iPhone Duo / iPad multitasking: build with Xcode 27.1+, support all orientations in `UISupportedInterfaceOrientations`, and do not set `UIRequiresFullScreen`. Otherwise iOS shows the app (and the chat) in a centered, letterboxed window.

Do not add Lottie or Netomi binary frameworks manually; the package manages them.

## Option 1 — Swift Package Manager (recommended)

1. In Xcode: **Project > Package Dependencies**, add `https://github.com/msgai/netomi-chat-ios.git`.
2. Select tag `2.5.0`.
3. Choose products:
   - `Netomi` – base SDK.
   - `Netomi` + `NetomiAnalytics` – opt in to analytics (Mixpanel).
   - `Netomi` + `NetomiVoiceSTT` – opt in to voice/mic input.
4. Use it:

   ```swift
   import Netomi

   // Only when NetomiAnalytics is linked:
   import NetomiAnalytics
   NetomiAnalyticsSupport.enable()   // call before initializing NetomiChat
   ```

   Voice input needs only `import NetomiVoiceSTT` (or just linking the product); it registers itself. Without the product, the mic control stays hidden.

5. Initialise once and launch — see [Integration guide](integration.md).

Do not mix installation methods in one app target.

## Managed dependencies

| Dependency | Version range | Pulled in by |
| --- | --- | --- |
| `mixpanel-swift` | `7.1.0..<8.0.0` (`upToNextMajor`) | `NetomiAnalytics` |
| `speech-sdk-spm` (Microsoft Speech SDK) | `1.53.0..<1.54.0` (`upToNextMinor`) | `NetomiVoiceSTT` |

Do not add separate versions unless Netomi support asks. AWS IoT and Lottie are embedded inside the core binary and are never separate dependencies.

## CocoaPods (no longer supported)

Netomi no longer publishes new `NetomiChatSDK` CocoaPods releases (base pod and `/Analytics` subspec). Already-published versions stay installable. `NetomiChatSDK.podspec` in this repo is frozen at 1.32.6. Voice input is not available through CocoaPods. Separately, CocoaPods.org plans a Trunk read-only test window on November 1–7, 2026 and permanent read-only on December 2, 2026 ([announcement](https://blog.cocoapods.org/CocoaPods-Specs-Repo/)).

### Migrating from CocoaPods to Swift Package Manager

1. Note whether your `Podfile` uses `pod 'NetomiChatSDK'` and/or `pod 'NetomiChatSDK/Analytics'`.
2. Run `pod deintegrate`; remove those lines (or the whole `Podfile` if it was the only dependency).
3. Close `.xcworkspace`, open the `.xcodeproj`.
4. Add the SPM package (Option 1): `Netomi`; plus `NetomiAnalytics` if you used the Analytics subspec; plus `NetomiVoiceSTT` if you want voice. Use the version you were pinned to.
5. Remove manually vendored copies of AWS IoT Core, Lottie or Mixpanel (duplicates cause duplicate-symbol errors).
6. Build. `import Netomi`, `import NetomiAnalytics` and `NetomiAnalyticsSupport.enable()` are unchanged.
7. Delete `Podfile.lock` and `Pods/`.

Problems? See the [Runbook](runbook.md).

## Run the example apps

Both apps consume the package from GitHub via SPM.

- UIKit: open `Example/UIKIt/NetomiSampleApp.xcodeproj`, set `botRefId` and `env` in `NetomiSampleApp/Views/Controllers/HomeViewController.swift`, build and run.
- SwiftUI: open `Example/SwiftUI/NetomiSwiftUISampleApp.xcodeproj`, set `botRefId` and `env` in `NetomiSwiftUISampleAppApp.swift`, build and run.

Next: [Integration guide](integration.md).
