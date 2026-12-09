---
title: Netomi Mobile Chat SDK (iOS)
summary: Swift Package distribution of the Netomi iOS Chat SDK - AI chat, live agent handoff, push, theming and optional analytics/voice.
owner: Netomi
status: active
type: library
lastReviewed: 2026-12-03
---

# netomi-chat-ios

## Overview

The **Netomi iOS Chat SDK** adds a fully managed AI chat experience to your
app. It supports:

- 💬 Rich media responses, file attachments, and forms
- 🧑‍💼 Live agent handoff
- 🔔 Push notifications (via your app's own APNs/FCM token)
- 🎨 Flexible UI styling (via the Netomi Dashboard or in code)
- 🔐 Optional JWT-authenticated sessions
- 🎙️ Voice input/output

## Architecture

One Swift package: a prebuilt `NetomiCore` binary, a thin `Netomi` wrapper target, and optional `NetomiAnalytics` (Mixpanel) and `NetomiVoiceSTT` (Microsoft Speech SDK) modules. See [Architecture](docs/architecture.md).

## Getting started

The three steps below get a basic chat running. See [Installation](docs/installation.md) and [Usage](docs/usage.md) for full details and options. More: [Getting started](docs/getting-started.md).

### 1. Install

Add the package with **Swift Package Manager** (recommended) using tag
`2.6.0`:

```text
https://github.com/msgai/netomi-chat-ios.git
```

> ⚠️ CocoaPods is **no longer supported** (base pod and the `/Analytics` subspec alike): Netomi no longer publishes new `NetomiChatSDK` CocoaPods releases. Swift Package Manager is the only supported method. See [Installation](docs/installation.md#migrating-from-cocoapods-to-swift-package-manager) for the full timeline and CocoaPods → SPM migration guide.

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
hiding/resuming, and more, continue to the [Usage](docs/usage.md) guide.

### ✅ Prerequisites (at a glance)

- iOS 16 or later
- Xcode 26+
- UIKit or SwiftUI (both supported)
- Swift Package Manager. CocoaPods is no longer supported for new integrations. Manual framework integration is **not** supported.
- Your Netomi bot credentials (`botRefId`, `environment`)

Full details, including managed dependency versions, are in [Installation](docs/installation.md).

### 🧪 Example Apps

Two example iOS apps are included in `/Example`, both integrating the SDK via Swift Package Manager.

#### UIKit example

1. Open `Example/UIKIt/NetomiSampleApp.xcodeproj`.
2. In `HomeViewController.swift`, replace the `botRefId` placeholder and `env` with your
   own values.
3. Build & run on a simulator or device.

#### SwiftUI example

1. Open `Example/SwiftUI/NetomiSwiftUISampleApp.xcodeproj`.
2. In `NetomiSwiftUISampleAppApp.swift`, replace the `botRefId` placeholder and `env` with your
   own values.
3. Build & run on a simulator or device.

## Configuration

See [Configuration](docs/configuration.md): package products and runtime settings, with links to the topic guides.

## Security and access

The bundled privacy manifest and guidance for keeping secrets and PII out of the SDK.
**Read this when** you are preparing an App Store submission or a privacy review.

See [Security and access](docs/security.md).

## Operations and troubleshooting

Common issues, debugging guidance, and frequently asked questions.
**Read this when** something isn't working or you want a quick answer.

See [Runbook](docs/runbook.md).

## Integration guide

### 🧭 [Integration guide](docs/integration.md)

Index of all the guides below, in reading order.
**Read this when** you want to see how the pages fit together.

### 🚀 [Getting started](docs/getting-started.md)

Prerequisites, a three-step quick start and the example apps.
**Read this when** you want the fastest path to a running chat.

### 📦 [Installation](docs/installation.md)

Swift Package Manager, CocoaPods (no longer supported) with a migration guide, and managed dependencies.
**Read this when** you are adding the SDK to a project for the first time, or migrating off CocoaPods.

### ▶️ [Usage](docs/usage.md)

Initialize, launch, hide, resume, and reset the chat.
**Read this when** you need the core chat lifecycle.

### 🎨 [UI Theming](docs/ui-theming.md)

Customize colors, headers, footers, message bubbles, and other visual styling in code.
**Read this when** the Netomi Dashboard styling is not enough.

### 🔔 [Push Notifications](docs/push-notifications.md)

Register device push tokens, and handle token refresh.
**Read this when** chat replies should arrive as push notifications.

### 🔐 [Events & Authentication](docs/events-and-auth.md)

Use JWT auth, receive SDK events, send events back, and handle reauthorization.
**Read this when** your bot uses authenticated sessions or you need event callbacks.

### ⚙️ [Advanced](docs/advanced.md)

Initial menus, custom parameters, custom API headers, audio session, and logging.
**Read this when** you need finer control beyond the basic flow.

### 🔄 [Migration Guide](docs/migration.md)

Removed APIs and their replacements.
**Read this when** upgrading and your build reports a missing `setFCMToken`, `typingMessageCornerRadius` or `sendBackgroundColor`.

## Deployment and release

See [Deployment and release](docs/deployment.md).

## Testing

See [Testing](docs/testing.md). There is no automated test target; verify with the apps in `Example/`.

## Contributing

See [Contributing](docs/contributing.md).

## Owner and getting help

- Owner: Netomi
- Status: active

For SDK issues or integration help:

- 📘 [Netomi Website](https://www.netomi.com)
- 📩 [support@netomi.com](mailto:support@netomi.com)

### 📄 License

```text
© 2026 Netomi. All rights reserved.
The Netomi Mobile Chat SDK may include its own license terms.
Refer to Netomi's official documentation for legal details.
```
