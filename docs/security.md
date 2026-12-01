---
title: Security and access
summary: Privacy manifest, JWT/session handling and guidance for keeping secrets and PII out of the Netomi iOS Chat SDK.
owner: Netomi Mobile SDK Team
status: active
type: library
lastReviewed: 2026-05-01
---

# Security and access

[← Back to README](../README.md)

Use this page for App Store submissions, privacy reviews or hardening an integration.

## Privacy manifest

The SDK ships an Apple privacy manifest (`PrivacyInfo.xcprivacy`). It declares:

- Collected data types: none declared by the SDK.
- Tracking: `NSPrivacyTracking` is `false`; no tracking domains.
- Required-reason APIs: `UserDefaults` (SDK state/preferences) and file timestamp APIs (file/media handling).

Xcode aggregates manifests into the App Store privacy report. You remain responsible for declaring data **your app** collects, including user attributes you pass to the SDK.

## Authentication and sessions

- Bots configured for authenticated sessions identify users with a JWT provided at launch and on reauthorization; see [Events & Authentication](events-and-auth.md).
- Generate JWTs server-side, scope them to the user and short-lived, and refresh through the reauthorization flow rather than embedding long-lived tokens in the app.
- Call `clearChatSession()` on logout or account switch.
- Error events and handler text are masked (`***`) for tokens, credentials and PII before delivery; see [masking rules](events-and-auth.md#sensitive-values-in-error-events).

## Keep secrets out of the SDK

- Custom parameters (`setCustomParameter(_:)`, `sendCustomParameter(name:value:)`) are metadata, not credentials. No passwords, tokens or secrets.
- Custom API headers (`updateApiHeaderConfiguration(headers:)`) are sent with every SDK API call. Avoid long-lived secrets.
- Avoid PII unless your privacy policy and bot configuration call for it. Anything passed may be transmitted off-device.
- This repo holds no secrets; example apps use placeholder `botRefId` values.

## Pre-submission checklist

- [ ] The app's own `PrivacyInfo.xcprivacy` covers data your app collects, including attributes passed to the SDK.
- [ ] JWTs are generated server-side and refreshed via reauthorization.
- [ ] No secrets in custom parameters or headers.
- [ ] SDK logging is `.none` in production ([Advanced](advanced.md)).

Problems: [Runbook](runbook.md).
