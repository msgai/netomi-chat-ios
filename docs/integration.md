---
title: Integration guide
summary: Core chat lifecycle for host apps — initialise, launch, hide, resume and reset the Netomi chat — plus a map of the topic guides.
owner: Netomi Mobile SDK Team
status: active
type: library
lastReviewed: 2026-05-01
---

# Integration guide

[← Back to README](../README.md)

Typical flow: add the package ([Getting started](getting-started.md)), call `initialize(...)` once at app startup, then `launch()` when the user taps your chat button. Everything else is optional.

| Topic | Guide |
| --- | --- |
| Style the chat in code | [UI Theming](ui-theming.md) |
| Push notifications | [Push Notifications](push-notifications.md) |
| JWT auth, SDK events, reauthorization | [Events & Authentication](events-and-auth.md) |
| Initial menu, custom parameters, headers, audio, logging | [Advanced](advanced.md) |
| Removed APIs | [Migration Guide](migration.md) |
| Privacy and secrets | [Security](security.md) |
| Problems | [Runbook](runbook.md) |

## Initialize SDK

Do this once, e.g. in `application(_:didFinishLaunchingWithOptions:)`.

```swift
NetomiChat.shared.initialize(
    botRefId: "YOUR_BOT_REF_ID",
    env: .USProd
)
```

Parameters (`botRefId`, `env`, `isDynamicEnv`) are listed in [Configuration](configuration.md#initialisation).

```swift
NetomiChat.shared.initialize(botRefId: "YOUR_BOT_REF_ID", env: .QA, isDynamicEnv: true)
```

Duplicate calls with the same `botRefId`, `env` and `isDynamicEnv` are ignored. If any value changes, the SDK resets its state and initialises with the new configuration. Most styling can be set in the Netomi Dashboard; for code-level styling see [UI Theming](ui-theming.md).

### (Optional) Handle Initialization Errors

`initialize(...)` accepts an optional `errorHandler`, called on the main thread once per failure.

```swift
NetomiChat.shared.initialize(
    botRefId: "YOUR_BOT_REF_ID",
    env: .USProd,
    errorHandler: { error in
        print("Initialization failed:", error.localizedDescription)
        print("Type:", error.type ?? "-")
        print("Code:", error.exceptionCode ?? "-")
        print("Status:", error.statusCode.map(String.init) ?? "-")
        print("Message:", error.statusMessage ?? "-")
    }
)
```

It also works together with `isDynamicEnv:`. The same error is delivered as an `.error` event through `getEventUpdatesFromSDK` whether or not a handler is passed ([details](events-and-auth.md#initialization-error-events)). Sensitive values are masked with `***` in both ([masking rules](events-and-auth.md#sensitive-values-in-error-events)).

| Situation | `type` | `exceptionCode` | `statusCode` | `statusMessage` |
| --- | --- | --- | --- | --- |
| `botRefId` empty or blank (reported immediately, before `initialize` returns) | `invalid_state` | `REQUIRED_BOT_REFERENCE_ID` | none | `Bot reference ID is required to launch the SDK.` |
| `botRefId` invalid or unknown | `invalid_state` | `INVALID_BOT_REFERENCE_ID` | `403` | `Bot reference ID is invalid or not found.` |
| No internet connection | `network_unavailable` | `NO_NETWORK` | `-1009` | "check your network" message |
| Request timed out | `config_fetch_failed` | `BOT_CONFIG_FETCH_FAILED` | `-1001` | timeout message |
| Connection lost | `config_fetch_failed` | `BOT_CONFIG_FETCH_FAILED` | `-1005` | connection-lost message |
| Any other failure loading bot configuration | `config_fetch_failed` | `BOT_CONFIG_FETCH_FAILED` | HTTP or system code | Server or system message |

If the server returns its own `type` or `exceptionCode`, they are passed through unchanged. Each failure is reported once; `launch()` reports its own errors through its own `errorHandler`.

### (Optional) Check Initialization State

```swift
let isReady = NetomiChat.isInitialized(botRefId: "YOUR_BOT_REF_ID", environment: .USProd)
// Dynamic env: pass the same isDynamicEnv used at initialize
let isReadyDynamic = NetomiChat.isInitialized(botRefId: "YOUR_BOT_REF_ID", environment: .QA, isDynamicEnv: true)
```

Returns `true` only when `botRefId`, `environment` and `isDynamicEnv` all match the initialised configuration. Do **not** gate `initialize()` or `launch()` on it.

## Launch Chat

Launch APIs are fire-and-forget; use `launchAsync()` only to confirm the UI was shown.

```swift
// Basic (recommended)
NetomiChat.shared.launch()

// With error handling (called only if the chat cannot be shown; not a completion callback)
NetomiChat.shared.launch(jwt: nil, errorHandler: { error in print("Chat launch failed:", error) })

// With initial query
NetomiChat.shared.launchWithQuery("Hello, I need help", jwt: nil)

// With custom animation
let animation = NCWAnimationConfig(animationType: .fade, duration: 0.35)
NetomiChat.shared.launch(jwt: nil, animationConfig: animation)
NetomiChat.shared.launchWithQuery("Hello, I need help", jwt: nil, animationConfig: animation)
```

Launch errors are masked like initialization errors ([rules](events-and-auth.md#sensitive-values-in-error-events)). A `jwt` is needed only for authenticated bots; see [Events & Authentication](events-and-auth.md).

| `NCWAnimationConfig` option | Description | Default |
| --- | --- | --- |
| `animationType` | `.system`, `.fade`, or other supported preset | `.system` |
| `duration` | Seconds | `0.3` |

### launchAsync

```swift
let launched = await NetomiChat.shared.launchAsync(
    jwt: nil,
    animationConfig: NCWAnimationConfig(animationType: .fade)
)
let launchedWithQuery = await NetomiChat.shared.launchWithQueryAsync("Hello, I need help", jwt: nil)
```

`true` means the chat UI was presented; `false` means it could not be presented at this time.

## Manage Chat UI Visibility

`hideChat` and `resumeChat` are synchronous and run on the main thread.

```swift
if NetomiChat.shared.isChatVisible() { /* chat is on screen */ }

// Resume a hidden chat (no-op if none). Default animation: .system, 0.3s
NetomiChat.shared.resumeChat(animationConfig: NCWAnimationConfig(animationType: .fade))

// Hide or destroy
NetomiChat.shared.hideChat(mode: .hide, animationConfig: NCWAnimationConfig(animationType: .fade, duration: 0.25))
```

- `.hide` keeps the UI off-screen so it can be resumed.
- `.destroy` tears the UI down so the next open starts fresh.
- `animationConfig` is optional.

## Clear Current Chat Session

```swift
NetomiChat.shared.clearChatSession()
```

Logs the user out: ends any active conversation, dismisses the chat UI if visible, and clears stored session state. Use it, for example, after a user logs out.
