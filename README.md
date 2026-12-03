---
title: Netomi Mobile Chat SDK (iOS)
summary: Swift Package distribution of the Netomi iOS Chat SDK - AI chat, live agent handoff, push, theming and optional analytics/voice.
owner: Netomi Mobile SDK Team
status: active
type: library
lastReviewed: 2026-05-20
---

# netomi-chat-ios

## Overview

The **Netomi iOS Chat SDK** adds a fully managed AI chat experience to an iOS app (UIKit or SwiftUI, iOS 16+): rich media responses, file attachments and forms, live agent handoff, push notifications (using your app's own APNs/FCM token), Dashboard or in-code UI styling, optional JWT-authenticated sessions, and optional voice input. This repository is its Swift Package distribution plus two example apps.

## Architecture

One Swift package: a prebuilt `NetomiCore` binary, a thin `Netomi` wrapper target, and optional `NetomiAnalytics` (Mixpanel) and `NetomiVoiceSTT` (Microsoft Speech SDK) modules. This is a single-package repo with no per-module READMEs. See [Architecture](docs/architecture.md), which links to the topic guides.

## Getting started

Add `https://github.com/msgai/netomi-chat-ios.git` with Swift Package Manager at tag `2.5.0` (CocoaPods is no longer supported), then:

```swift
import Netomi

NetomiChat.shared.initialize(botRefId: "YOUR_BOT_REF_ID", env: .USProd)  // once, at app launch
NetomiChat.shared.launch()                                              // e.g. on button tap
```

Prerequisites, package products, example apps and CocoaPods migration: [Getting started](docs/getting-started.md).

## Configuration

See [Configuration](docs/configuration.md).

## Security and access

See [Security](docs/security.md) (privacy manifest, JWT handling, keeping secrets and PII out of the SDK).

## Operations and troubleshooting

See [Runbook](docs/runbook.md) (debugging, common issues, FAQ).

## Integration guide

See [Integration guide](docs/integration.md) for initialize/launch/hide/resume/reset, plus topic guides: [UI theming](docs/ui-theming.md), [Push notifications](docs/push-notifications.md), [Events and authentication](docs/events-and-auth.md), [Advanced](docs/advanced.md), [Migration](docs/migration.md).

## Deployment and release

See [Deployment and release](docs/deployment.md).

## Testing

See [Testing](docs/testing.md). There is no automated test target; verify with the apps in `Example/`.

## Contributing

See [Contributing](docs/contributing.md).

## Owner and getting help

- Owner: Netomi Mobile SDK Team
- Status: active
- Help: [support@netomi.com](mailto:support@netomi.com) or the [Netomi website](https://www.netomi.com)
- License: © 2026 Netomi. All rights reserved. The SDK may include its own license terms; see Netomi's official documentation for legal details.
