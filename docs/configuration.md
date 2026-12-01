---
title: Configuration
summary: Everything a host app can configure — SDK initialisation, package products, Info.plist settings and runtime options.
owner: Netomi Mobile SDK Team
status: active
type: library
lastReviewed: 2026-05-01
---

# Configuration

[← Back to README](../README.md)

The SDK has no config files or environment variables. It is configured through code and package selection.

## Initialisation

`NetomiChat.shared.initialize(botRefId:env:isDynamicEnv:errorHandler:)`

| Parameter | Meaning |
| --- | --- |
| `botRefId` | Bot reference ID from Netomi. Empty/blank is reported as `REQUIRED_BOT_REFERENCE_ID`. |
| `env` | `.USProd`, `.SGProd`, `.EUProd`, `.QA`, `.QAInternal`, `.Development`. |
| `isDynamicEnv` | Optional; `true` only if the bot uses dynamic SDK configuration. |
| `errorHandler` | Optional; main-thread callback on failure. Error table in [Integration guide](integration.md#optional-handle-initialization-errors). |

The `env` cases come from the `NetomiCore` binary, which is not in this repo; the example apps use `.USProd`, and a comment in `HomeViewController.swift` also mentions `.INProd`. Confirm the region for your bot with Netomi support.

Repeating `initialize` with identical values is ignored; changing any value resets state.

## Package products

Selected in Xcode (see [Getting started](getting-started.md)): `Netomi`, `NetomiAnalytics` (call `NetomiAnalyticsSupport.enable()` before initialising), `NetomiVoiceSTT`. The core version is the release tag and the `NetomiCore` binary URL/checksum in `Package.swift`.

## Host app Info.plist

| Key | Guidance |
| --- | --- |
| `UISupportedInterfaceOrientations` | Support all orientations for iPhone Duo/iPad multitasking. |
| `UIRequiresFullScreen` | Do not set it (letterboxed chat otherwise). |
| `UIUserInterfaceStyle` | Do not lock it if you use theme mode `auto`; see [UI Theming](ui-theming.md#auto-requires-your-app-to-support-both-appearances). |

## Runtime options (set before `launch()` unless noted)

| Area | API | Docs |
| --- | --- | --- |
| Styling | `update*Configuration(config:)`, `theme(.dark)`, `overrideThemeMode(_:)` (immediate), `clearUIConfigurationOverrides()` (immediate) | [UI Theming](ui-theming.md) |
| Push | `setPushToken(_:)` | [Push Notifications](push-notifications.md) |
| Auth | `launch(jwt:)`, `sendEventToSdk(...)` | [Events & Authentication](events-and-auth.md) |
| Initial menu, custom parameters, API headers, audio session, logging | `setInitialMenu`, `setCustomParameter`/`sendCustomParameter`, `updateApiHeaderConfiguration(headers:)`, `configureAudioSession(...)`, `setupLogging(level:)` (default `.none`) | [Advanced](advanced.md) |
