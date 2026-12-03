---
title: Getting started
summary: Prerequisites, installing the Netomi iOS Chat SDK via Swift Package Manager, first launch, and the example apps.
owner: Netomi Mobile SDK Team
status: active
type: library
lastReviewed: 2026-05-20
---

# Getting started

> **Swift Package Manager is the only supported integration method.** Do not mix installation methods in one app target. Manual framework integration is not supported.

## Prerequisites

- iOS 16 or later (`Package.swift`: `.iOS(.v16)`), Xcode 26+, Swift tools 5.9.
- UIKit or SwiftUI (both supported).
- Netomi bot credentials: `botRefId` and the environment.
- For iPhone Duo / iPad multitasking: build with Xcode 27.1+, support all orientations in `UISupportedInterfaceOrientations`, and do not set `UIRequiresFullScreen`. Otherwise iOS shows the app (and the chat) in a letterboxed window.

> Do not add Lottie, AWS IoT or Netomi binary frameworks manually. They are embedded in the `NetomiCore` binary or managed by the package.

## 1. Install with Swift Package Manager

1. In Xcode: **Project > Package Dependencies**, add `https://github.com/msgai/netomi-chat-ios.git`.
2. Select tag `2.5.0` (the version `Package.swift` points its binary at).
3. Choose package products:

   | Product | Add it when |
   | --- | --- |
   | `Netomi` | Always: the base SDK. |
   | `NetomiAnalytics` | You want optional analytics (Mixpanel). Also add `Netomi`. |
   | `NetomiVoiceSTT` | You want voice/mic input (Microsoft Speech SDK). Also add `Netomi`. |

4. Import:

   ```swift
   import Netomi

   // Only when NetomiAnalytics is linked:
   import NetomiAnalytics
   NetomiAnalyticsSupport.enable()   // call before initializing NetomiChat
   ```

   `import NetomiVoiceSTT` needs no further call: linking the product enables voice input automatically. Without it the mic control stays hidden. See [Architecture](architecture.md).

## 2. Initialize once at app launch

```swift
NetomiChat.shared.initialize(botRefId: "YOUR_BOT_REF_ID", env: .USProd)
```

## 3. Launch the chat

```swift
NetomiChat.shared.launch()
```

Lifecycle details (hide, resume, async launch, errors) are in the [Integration guide](integration.md).

## Example apps

Both apps in `Example/` consume the SDK through Swift Package Manager.

- UIKit: open `Example/UIKIt/NetomiSampleApp.xcodeproj`, set the `botRefId` placeholder and `env` in `HomeViewController.swift`, then run.
- SwiftUI: open `Example/SwiftUI/NetomiSwiftUISampleApp.xcodeproj`, set the `botRefId` placeholder and `env` in `NetomiSwiftUISampleAppApp.swift`, then run.

## Managed dependency versions

| Dependency | Range | Pulled in by |
| --- | --- | --- |
| Mixpanel Swift | `7.1.0..<8.0.0` | `NetomiAnalytics` only |
| Microsoft Cognitive Services Speech SDK (`speech-sdk-spm`) | `1.53.0..<1.54.0` | `NetomiVoiceSTT` only |

Do not add separate copies unless Netomi support asks you to.

## CocoaPods is no longer supported

Netomi no longer publishes new `NetomiChatSDK` CocoaPods releases (base pod and `/Analytics` subspec). Earlier versions stay installable. The repo still contains `NetomiChatSDK.podspec` (version `1.32.6`, subspecs `Core` and `Analytics`); it is legacy. Voice input was never available via CocoaPods.

CocoaPods.org's own Trunk changes are separate: read-only test window Nov 1–7, 2026; permanently read-only Dec 2, 2026 ([source](https://blog.cocoapods.org/CocoaPods-Specs-Repo/)).

### Migrating from CocoaPods to SPM

1. Note whether your `Podfile` uses `NetomiChatSDK` and/or `NetomiChatSDK/Analytics`.
2. Run `pod deintegrate`, remove those lines (or the whole `Podfile`), and open the `.xcodeproj` instead of the `.xcworkspace`.
3. Add the package as above: `Netomi` (base), plus `NetomiAnalytics` if you used the Analytics subspec, plus `NetomiVoiceSTT` if you want voice. Use the version you were pinned to.
4. Remove manually vendored AWS IoT Core, Lottie or Mixpanel copies (duplicate-symbol errors otherwise).
5. Build. `import Netomi`, `import NetomiAnalytics` and `NetomiAnalyticsSupport.enable()` are unchanged. Then delete `Podfile.lock` and `Pods/`.

Problems? See the [Runbook](runbook.md).
