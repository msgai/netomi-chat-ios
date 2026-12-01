---
title: Deployment and release
summary: How the SDK is distributed (Swift Package Manager + GitHub release binary) and what changes in a release.
owner: Netomi Mobile SDK Team
status: active
type: library
lastReviewed: 2026-05-01
---

# Deployment and release

[← Back to README](../README.md)

## Distribution

- Consumers add `https://github.com/msgai/netomi-chat-ios.git` through Swift Package Manager and pin a tag (currently `2.5.0`).
- The core binary is downloaded from `https://github.com/msgai/netomi-chat-ios/releases/download/v2.5.0/NetomiCore.xcframework.zip` and verified against the `checksum` in the `binaryTarget` of `Package.swift`.
- CocoaPods is no longer supported; `NetomiChatSDK.podspec` stays at 1.32.6 and is not updated for new releases.

## What a release touches

Keep these in sync:

1. `Package.swift` – `binaryTarget` `url` (release tag in the path) and `checksum` of the new `NetomiCore.xcframework.zip`.
2. Version strings in docs (`2.5.0` in [README](../README.md) and [Getting started](getting-started.md)).
3. Git tag / GitHub release carrying the xcframework zip asset.

Raising `platforms`, the Mixpanel range (`7.1.0..<8.0.0`) or the Speech SDK range (`1.53.0..<1.54.0`) is a consumer-visible change; document it in [Getting started](getting-started.md).

The release automation (building the xcframework, uploading the asset) is not part of this repository.

## Example apps

`Example/` apps reference the published package by URL; they are not shipped.
