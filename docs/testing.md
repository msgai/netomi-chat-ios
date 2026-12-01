---
title: Testing
summary: How to verify changes to the SDK distribution package; there is no automated test target.
owner: Netomi Mobile SDK Team
status: active
type: library
lastReviewed: 2026-05-01
---

# Testing

[← Back to README](../README.md)

`Package.swift` declares no test targets and the repo has no CI configuration, so there are no automated tests to run here.

## Manual verification

1. Open an example app (`Example/UIKIt/NetomiSampleApp.xcodeproj` or `Example/SwiftUI/NetomiSwiftUISampleApp.xcodeproj`).
2. Set a valid `botRefId` and `env` (see [Getting started](getting-started.md#run-the-example-apps)).
3. Build and run on a simulator or device; tap the chat button and confirm the chat opens.
4. For package changes, also verify each product resolves and builds: `Netomi` alone, `Netomi` + `NetomiAnalytics`, `Netomi` + `NetomiVoiceSTT`.

## Notes

- `_NCWNetomiMixpanelAdapter` exposes DEBUG-only hooks (`setTestHooksForTesting`) used by tests that live outside this repo.
- The examples resolve the package from GitHub, not from your working copy; to test local edits, point an app at the local package folder in Xcode.
- Core chat behaviour lives in the binary and is not testable from this repo.
