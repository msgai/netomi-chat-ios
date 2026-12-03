---
title: Deployment and release
summary: How the Netomi iOS Chat SDK is distributed (SPM tag plus binary release asset) and what must stay in sync when releasing.
owner: Netomi Mobile SDK Team
status: active
type: library
lastReviewed: 2026-05-20
---

# Deployment and release

## Distribution

- **Swift Package Manager only.** Consumers add `https://github.com/msgai/netomi-chat-ios.git` at a version tag (currently `2.5.0` in the docs).
- The closed-source core ships as a **binary release asset**: `Package.swift` declares `NetomiCore` as a `binaryTarget` with a `url` of `https://github.com/msgai/netomi-chat-ios/releases/download/v2.5.0/NetomiCore.xcframework.zip` and a `checksum`.
- CocoaPods is no longer supported; `NetomiChatSDK.podspec` (`1.32.6`) is legacy and no new pod versions are published.

## Releasing a version

There is no CI or release script in this repository. Based on what the files require, a release must keep these in sync:

1. Upload the new `NetomiCore.xcframework.zip` to the GitHub release for the version.
2. Update the `NetomiCore` `url` version segment and `checksum` in `Package.swift`.
3. Update `Package.resolved` if dependency ranges change (Mixpanel `7.1.0` up to next major; Speech SDK `1.53.0` up to next minor).
4. Update the version tag mentioned in `README.md` and [Getting started](getting-started.md).
5. Tag the repository with the version.

A checksum mismatch on the consumer side is resolved by resetting package caches (see [Runbook](runbook.md)). Breaking removals are documented in [Migration](migration.md).
