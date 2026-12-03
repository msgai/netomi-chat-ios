---
title: Integration guide
summary: How an app integrates the Netomi iOS Chat SDK - initialize, launch, hide/resume, reset - and an index of the topic guides.
owner: Netomi Mobile SDK Team
status: active
type: library
lastReviewed: 2026-05-20
---

# Integration guide

Typical flow: install ([Getting started](getting-started.md)), call `initialize(...)` once at app startup, call `launch()` when the user taps your chat button. Everything else is optional.

## Topic guides

| Guide | Read it when |
| --- | --- |
| [UI theming](ui-theming.md) | Dashboard styling is not enough and you need code-level colors, header, footer, bubbles, dark mode. |
| [Push notifications](push-notifications.md) | Chat replies should arrive as push notifications (`setPushToken(_:)`). |
| [Events and authentication](events-and-auth.md) | Your bot uses JWT sessions, or you need SDK event callbacks / `sendEventToSdk`. |
| [Advanced](advanced.md) | Initial menu, custom parameters, custom API headers, audio session, logging. |
| [Migration](migration.md) | Upgrading and a build reports a removed API. |
| [Security](security.md) | Privacy manifest, handling of secrets and PII. |
| [Runbook](runbook.md) | Something is not working; FAQ. |

## Initialize SDK

Initialize **once** with your bot reference ID and environment, e.g. in `application(_:didFinishLaunchingWithOptions:)`.

```swift
NetomiChat.shared.initialize(botRefId: "YOUR_BOT_REF_ID", env: .USProd)
```

- `botRefId`: your Netomi bot reference ID.
- `env`: `.USProd`, `.SGProd`, `.EUProd`, `.QA`, `.QAInternal` or `.Development`.
- `isDynamicEnv`: optional; pass `true` only when your bot is configured for dynamic SDK configuration.

```swift
NetomiChat.shared.initialize(botRefId: "YOUR_BOT_REF_ID", env: .QA, isDynamicEnv: true)
```

Duplicate calls with the same `botRefId`, `env` and `isDynamicEnv` are ignored. If any value changes, the SDK resets its state and initializes with the new configuration. Most visual styling can be set in the Netomi Dashboard; see [UI theming](ui-theming.md) for code-level overrides.

### (Optional) Handle initialization errors

`initialize(...)` accepts an optional `errorHandler`, called on the main thread once per failure.

```swift
NetomiChat.shared.initialize(
    botRefId: "YOUR_BOT_REF_ID",
    env: .USProd,
    errorHandler: { error in
        print("Initialization failed:", error.localizedDescription)
        print("Type:", error.type ?? "-", "Code:", error.exceptionCode ?? "-")
        print("Status:", error.statusCode.map(String.init) ?? "-", "Message:", error.statusMessage ?? "-")
    }
)
```

It also works together with `isDynamicEnv`. The same error is delivered as an `.error` event through `getEventUpdatesFromSDK`, whether or not you pass a handler (see [Events and authentication](events-and-auth.md#initialization-error-events); sensitive values are masked with `***` in both, see [Sensitive values in error events](events-and-auth.md#sensitive-values-in-error-events)).

| Situation | `type` | `exceptionCode` | `statusCode` | `statusMessage` |
| --- | --- | --- | --- | --- |
| `botRefId` empty or blank (reported immediately, before `initialize` returns) | `invalid_state` | `REQUIRED_BOT_REFERENCE_ID` | none | `Bot reference ID is required to launch the SDK.` |
| `botRefId` invalid or unknown | `invalid_state` | `INVALID_BOT_REFERENCE_ID` | `403` | `Bot reference ID is invalid or not found.` |
| No internet connection | `network_unavailable` | `NO_NETWORK` | `-1009` | "check your network" message |
| Request timed out | `config_fetch_failed` | `BOT_CONFIG_FETCH_FAILED` | `-1001` | timeout message |
| Connection lost | `config_fetch_failed` | `BOT_CONFIG_FETCH_FAILED` | `-1005` | connection-lost message |
| Any other failure loading bot configuration | `config_fetch_failed` | `BOT_CONFIG_FETCH_FAILED` | HTTP or system code | server or system message |

If the server returns its own `type` or `exceptionCode`, they are passed through unchanged. Each failure is reported once; `launch()` reports its own errors through its own `errorHandler`.

### (Optional) Check initialization state

```swift
let isReady = NetomiChat.isInitialized(botRefId: "YOUR_BOT_REF_ID", environment: .USProd)
// Dynamic env: pass the same isDynamicEnv used at initialization
let isReadyDynamic = NetomiChat.isInitialized(botRefId: "YOUR_BOT_REF_ID", environment: .QA, isDynamicEnv: true)
```

Returns `true` only when `botRefId`, `environment` and `isDynamicEnv` all match the initialized configuration. Do **not** gate `initialize()` or `launch()` on it; repeated calls are safe.

## Launch chat

Launch APIs are fire-and-forget by default. Use `launchAsync()` only if you need confirmation that the UI was shown.

```swift
// Basic (recommended)
NetomiChat.shared.launch()

// With error handling: invoked only if the chat cannot be shown (not a completion callback)
NetomiChat.shared.launch(jwt: nil, errorHandler: { error in print("Chat launch failed:", error) })

// With initial query
NetomiChat.shared.launchWithQuery("Hello, I need help", jwt: nil)

// With custom animation
let animation = NCWAnimationConfig(animationType: .fade, duration: 0.35)
NetomiChat.shared.launch(jwt: nil, animationConfig: animation)
NetomiChat.shared.launchWithQuery("Hello, I need help", jwt: nil, animationConfig: animation)
```

Launch errors are masked the same way as the `.error` event; see [Events and authentication](events-and-auth.md#sensitive-values-in-error-events).

`NCWAnimationConfig`:

| Option | Description | Default |
| --- | --- | --- |
| `animationType` | `.system`, `.fade`, or another supported preset | `.system` |
| `duration` | Seconds | `0.3` |

A `jwt` is only needed for authenticated bots; see [Events and authentication](events-and-auth.md).

### launchAsync

```swift
let launched = await NetomiChat.shared.launchAsync(
    jwt: nil,
    animationConfig: NCWAnimationConfig(animationType: .fade)
)
let launchedWithQuery = await NetomiChat.shared.launchWithQueryAsync("Hello, I need help", jwt: nil)
```

`true` = chat UI presented; `false` = it could not be presented at this time (the SDK handles validation and state internally).

## Manage chat UI visibility

`hideChat` and `resumeChat` are synchronous and run on the main thread.

```swift
if NetomiChat.shared.isChatVisible() { /* ... */ }

// Resume a hidden chat (no-op if none is hidden)
NetomiChat.shared.resumeChat(animationConfig: NCWAnimationConfig(animationType: .fade))

// Hide or destroy
NetomiChat.shared.hideChat(mode: .hide, animationConfig: NCWAnimationConfig(animationType: .fade, duration: 0.25))
```

- `.hide`: keeps the UI off-screen so it can be resumed later.
- `.destroy`: tears down the UI so the next open starts fresh.
- `animationConfig` is optional.

## Clear the current chat session

Logs the user out and resets the session: ends any active conversation, dismisses the chat UI if visible, clears stored session state. Use it, for example, after the user logs out.

```swift
NetomiChat.shared.clearChatSession()
```
