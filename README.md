---
title: Netomi Mobile Chat SDK (iOS)
summary: Swift Package that adds the Netomi AI chat experience to UIKit and SwiftUI iOS apps.
owner: Netomi Mobile SDK Team
status: active
type: library
lastReviewed: 2026-05-01
---

# netomi-chat-ios

## Overview

The Netomi iOS Chat SDK adds a managed AI chat experience to a host app: rich media responses, attachments and forms, live agent handoff, push notifications (using the host app's own APNs/FCM token), dashboard- or code-driven styling, optional JWT-authenticated sessions, and optional voice input. UIKit and SwiftUI are both supported (iOS 16+).

This repository is the **distribution package** for the SDK: `Package.swift`, thin Swift wrapper targets, and two example apps. The chat engine itself ships as a prebuilt binary (`NetomiCore.xcframework`); its source is not in this repo.

## Architecture

Swift Package `NetomiChatSDK` with three library products layered on one binary target. Details, target graph and design notes: [Architecture](docs/architecture.md).

This is a single-package repo, so there are no per-module READMEs. Additional deep dives:

- [UI Theming](docs/ui-theming.md)
- [Push Notifications](docs/push-notifications.md)
- [Events & Authentication](docs/events-and-auth.md)
- [Advanced](docs/advanced.md)
- [Migration Guide](docs/migration.md)

## Getting started

```text
Xcode > Project > Package Dependencies > https://github.com/msgai/netomi-chat-ios.git  (tag 2.5.0)
Add product: Netomi
```

```swift
import Netomi
NetomiChat.shared.initialize(botRefId: "YOUR_BOT_REF_ID", env: .USProd)  // once, at app launch
NetomiChat.shared.launch()                                              // e.g. on button tap
```

Full steps (optional products, CocoaPods migration, example apps): [Getting started](docs/getting-started.md).

## Configuration

See [Configuration](docs/configuration.md).

## Security and access

See [Security](docs/security.md) (privacy manifest, JWT handling, keeping secrets and PII out of the SDK).

## Operations and troubleshooting

See [Runbook](docs/runbook.md) (debugging, common issues, FAQ).

## Integration guide

See [Integration guide](docs/integration.md) for initialising, launching, hiding, resuming and resetting the chat.

## Deployment and release

See [Deployment](docs/deployment.md).

## Testing

See [Testing](docs/testing.md).

## Contributing

See [Contributing](docs/contributing.md).

## Owner and getting help

- Owner: Netomi Mobile SDK Team
- Status: active
- Help: [support@netomi.com](mailto:support@netomi.com) or [netomi.com](https://www.netomi.com)
