---
title: Testing
summary: How to verify changes to the Netomi iOS Chat SDK package - there is no automated test target; use the example apps.
owner: Netomi Mobile SDK Team
status: active
type: library
lastReviewed: 2026-05-20
---

# Testing

`Package.swift` declares no test targets and the repo has no `Tests/` folder, so there is no `swift test` suite. The core is a prebuilt binary and is tested elsewhere.

## Verify changes manually

1. Open an example app: `Example/UIKIt/NetomiSampleApp.xcodeproj` or `Example/SwiftUI/NetomiSwiftUISampleApp.xcodeproj` (both resolve the package via SPM).
2. Set the `botRefId` placeholder and `env` (`HomeViewController.swift` / `NetomiSwiftUISampleAppApp.swift`).
3. Build and run on a simulator or device; check `initialize`, `launch`, hide/resume and any feature you touched.
4. When changing `NetomiAnalytics` or `NetomiVoiceSTT`, link that product in the example app and confirm the module builds in Release as well as Debug (voice activation was previously broken by LTO; see [Architecture](architecture.md)).

## Test hooks

`_NCWNetomiMixpanelAdapter` exposes `setTestHooksForTesting(_:)` under `#if DEBUG`, replacing the Mixpanel client with closures for `initialize`, `track`, `time` and `flush`.

Enable `.info` logging and watch `.error` events while testing ([Runbook](runbook.md)).
