---
title: Security and access
summary: Privacy manifest, authentication/session handling and guidance for keeping secrets and PII out of the Netomi iOS Chat SDK.
owner: Netomi Mobile SDK Team
status: active
type: library
lastReviewed: 2026-05-20
---

# Security and access

For App Store submissions, privacy reviews and hardening an integration.

## Privacy manifest

The SDK ships an Apple privacy manifest (`PrivacyInfo.xcprivacy`, inside the `NetomiCore` binary) that declares:

- Collected data types: none declared by the SDK.
- Tracking: `NSPrivacyTracking` is `false`; no tracking domains.
- Required-reason API usage: `UserDefaults` (SDK state/preferences) and file timestamp APIs (file/media handling).

Xcode aggregates manifests into the App Store privacy report. You must still declare data **your app** collects, including user attributes you pass to the SDK.

## Authentication and sessions

- Authenticated bots establish identity with a **JWT** passed at launch and on reauthorization; see [Events and authentication](events-and-auth.md).
- Generate JWTs server-side, scope them to the user, short-lived, and refresh through the reauthorization flow.
- Call `clearChatSession()` on logout or account switch.
- Error events and SDK console logs mask sensitive values with `***`; see [Sensitive values in error events](events-and-auth.md#sensitive-values-in-error-events).

## Keep secrets out of the SDK

- Custom parameters (`setCustomParameter(_:)`, `sendCustomParameter(name:value:)`) are metadata, not credentials. No passwords, tokens or secrets.
- Custom API headers (`updateApiHeaderConfiguration(headers:)`) go with every SDK API call; avoid long-lived secrets.
- Avoid PII unless your privacy policy and bot configuration call for it. Anything passed here may leave the device.

## Pre-submission checklist

- [ ] Your app's `PrivacyInfo.xcprivacy` declares data your app collects.
- [ ] JWTs are generated server-side and refreshed via reauthorization.
- [ ] No secrets in custom parameters or headers.
- [ ] SDK logging is `.none` in production (see [Advanced](advanced.md)).

Problems? See the [Runbook](runbook.md).
