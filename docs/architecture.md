---
title: Architecture
summary: Package targets, products and dependency graph of the Netomi iOS Chat SDK distribution.
owner: Netomi Mobile SDK Team
status: active
type: library
lastReviewed: 2026-05-01
---

# Architecture

[← Back to README](../README.md)

## Shape of the repo

This repo distributes the SDK; it does not contain the chat engine. The engine is `NetomiCore`, a prebuilt xcframework declared as a `binaryTarget` in `Package.swift` (downloaded from a GitHub release URL and verified by checksum). Everything under `Sources/` is a thin layer around it.

## Targets and products

| Target (path) | Product | Purpose |
| --- | --- | --- |
| `NetomiCore` (binary) | – | Chat engine and public API (`NetomiChat`, `NCW*` types). |
| `Netomi` (`Sources/Netomi`) | `Netomi` | Single line: `@_exported import NetomiCore`, so `import Netomi` exposes the whole API. |
| `NetomiAnalytics` (`Sources/NetomiAnalytics`) | `NetomiAnalytics` | Optional. `NetomiAnalyticsSupport.enable()` loads `_NCWAnalyticsDependencyLoader`, which wires `_NCWNetomiMixpanelAdapter` (wraps `Mixpanel`). Adapter has DEBUG-only test hooks. |
| `NetomiVoiceSTT` (`Sources/NetomiVoiceSTT`) | `NetomiVoiceSTT` | Optional speech-to-text. `NCWAzureSTTService` wraps the Microsoft Speech SDK. No public API. |
| `NetomiVoiceSTTAutoActivator` (`Sources/NetomiVoiceSTTAutoActivator`) | – | One Objective-C file whose `+load` calls `NetomiVoiceSTT_activateOnLoad()`, which registers the Azure STT provider with core (`NCWVoiceFactory.registerSTTProvider`, via the `@_spi(NetomiVoiceSTT)` boundary). |

```text
Netomi ──► NetomiCore (binary)
NetomiAnalytics ──► Netomi, NetomiCore, Mixpanel
NetomiVoiceSTT ──► Netomi, NetomiVoiceSTTAutoActivator, MicrosoftCognitiveServicesSpeech-iOS
```

## Design notes

- Optional features (analytics, voice) are separate products so that `Netomi` alone never links Mixpanel or the Microsoft Speech SDK.
- The auto-activator lives in its own Objective-C target because Swift cannot override `+load` and the tools version (5.9) predates mixed-language targets. `publicHeadersPath: "."` works around an SPM manifest-resolution quirk (see comment in `Package.swift`).
- `Sources/NetomiInternal/` (dependency loader and `_NCWInternalLottieView`) is not declared as a target in `Package.swift`.
- `NetomiChatSDK.podspec` is a legacy CocoaPods spec (`Core` and `Analytics` subspecs, version 1.32.6); CocoaPods is no longer supported.
- Runtime behaviour (network, real-time connection, UI) lives in the closed binary; this repo cannot be used to change it.

## Further reading

- [Integration guide](integration.md), [UI Theming](ui-theming.md), [Push Notifications](push-notifications.md), [Events & Authentication](events-and-auth.md), [Advanced](advanced.md), [Migration Guide](migration.md)
- [Configuration](configuration.md), [Deployment](deployment.md)
