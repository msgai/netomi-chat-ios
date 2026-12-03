---
title: Configuration
summary: Package-level and runtime configuration options of the Netomi iOS Chat SDK.
owner: Netomi Mobile SDK Team
status: active
type: library
lastReviewed: 2026-05-20
---

# Configuration

The SDK has no environment variables or config files. Configuration is the SPM products you link plus the runtime calls your app makes. Do all of it **before** `launch()` unless noted.

## Package-level

| What | Where | Notes |
| --- | --- | --- |
| Products linked | App's SPM dependencies | `Netomi` (base), `NetomiAnalytics`, `NetomiVoiceSTT`. See [Getting started](getting-started.md). |
| Analytics enable | `NetomiAnalyticsSupport.enable()` | Required only with `NetomiAnalytics`; call before initializing `NetomiChat`. |
| Voice input | Link `NetomiVoiceSTT` | No code; automatic. |
| Core binary | `Package.swift` `NetomiCore` binary target | Release URL + checksum; see [Deployment](deployment.md). |

## Runtime (host app)

| Setting | API | Documented in |
| --- | --- | --- |
| Bot, environment | `initialize(botRefId:env:isDynamicEnv:errorHandler:)`; `env` is `.USProd`, `.SGProd`, `.EUProd`, `.QA`, `.QAInternal`, `.Development` | [Integration guide](integration.md) |
| JWT | `launch(jwt:)` and variants | [Events and authentication](events-and-auth.md) |
| Push token | `setPushToken(_:)` | [Push notifications](push-notifications.md) |
| Theme mode, UI overrides | `overrideThemeMode(_:)`, `update*Configuration(config:)`, `clearUIConfigurationOverrides()` | [UI theming](ui-theming.md) |
| Initial menu | `setInitialMenu(_:)`, `clearInitialMenu()` | [Advanced](advanced.md) |
| Custom parameters / headers | `setCustomParameter(_:)`, `sendCustomParameter(name:value:)`, `updateApiHeaderConfiguration(headers:)` | [Advanced](advanced.md) |
| Audio session | `configureAudioSession(forceSpeakerOutput:disableSessionControl:)` | [Advanced](advanced.md) |
| Logging | `setupLogging(level:)`: `.none` (default), `.error`, `.info` | [Advanced](advanced.md) |

Most visual styling and the bot behavior itself come from the Netomi Dashboard; code-level settings override it. Never put secrets in custom parameters or headers ([Security](security.md)).
