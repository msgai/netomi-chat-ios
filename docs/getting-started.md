---
title: Getting started
summary: Prerequisites, a three-step quick start and the example apps for the Netomi iOS Chat SDK.
owner: Netomi
status: active
type: library
lastReviewed: 2026-12-03
---

# Getting started

The fastest path from zero to a running chat. Full details live in [Installation](installation.md) and [Usage](usage.md); the guide index is the [Integration guide](integration.md).

## Prerequisites (at a glance)

- iOS 16 or later
- Xcode 26+
- UIKit or SwiftUI (both supported)
- Swift Package Manager. CocoaPods is no longer supported for new integrations. Manual framework integration is **not** supported.
- Your Netomi bot credentials (`botRefId`, `environment`)

Full details, including managed dependency versions, are in [Installation](installation.md).

## Quick start

### 1. Install

Add the package with **Swift Package Manager** (recommended) using tag
`2.6.0`:

```text
https://github.com/msgai/netomi-chat-ios.git
```

> ⚠️ CocoaPods is **no longer supported** (base pod and the `/Analytics` subspec alike): Netomi no longer publishes new `NetomiChatSDK` CocoaPods releases. Swift Package Manager is the only supported method. See [Getting started](installation.md#migrating-from-cocoapods-to-swift-package-manager) for the full timeline and CocoaPods → SPM migration guide.

### 2. Initialize (once, at app launch)

```swift
import Netomi

NetomiChat.shared.initialize(
    botRefId: "YOUR_BOT_REF_ID",
    env: .USProd
)
```

### 3. Launch the chat

```swift
NetomiChat.shared.launch()
```

For prefilled queries, custom animations, async launch confirmation,
hiding/resuming, and more, continue to the [Integration guide](integration.md) guide.

## Example apps

Two example iOS apps are included in `/Example`, both integrating the SDK via Swift Package Manager.

### UIKit example

1. Open `Example/UIKIt/NetomiSampleApp.xcodeproj`.
2. In `HomeViewController.swift`, replace the `botRefId` placeholder and `env` with your
   own values.
3. Build & run on a simulator or device.

### SwiftUI example

1. Open `Example/SwiftUI/NetomiSwiftUISampleApp.xcodeproj`.
2. In `NetomiSwiftUISampleAppApp.swift`, replace the `botRefId` placeholder and `env` with your
   own values.
3. Build & run on a simulator or device.

Next: [Installation](installation.md), then [Usage](usage.md).
