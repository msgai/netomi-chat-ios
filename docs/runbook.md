---
title: Runbook
summary: Debugging guidance, common integration issues and FAQ for the Netomi iOS Chat SDK.
owner: Netomi
status: active
type: library
lastReviewed: 2026-12-09
---

# Runbook

[← Back to documentation index](../README.md)

> **What this guide covers:** common integration issues, how to debug them, and answers to frequently asked questions.
>
> **Read this when:** something is not working as expected, or you want a quick answer before reading a full guide.

---

## 🔍 Debugging guidance

Before diving into a specific symptom, turn on logging and observe SDK events. These two signals explain most issues.

### 1. Enable logging (debug builds only)

```swift
#if DEBUG
NetomiChat.shared.setupLogging(level: .info)
#endif
```

| Level | Use |
| --- | --- |
| `.none` | Recommended for production. |
| `.error` | Public SDK error logs only. |
| `.info` | Public info + error logs — best for development. |

> Keep logging at `.none` in production builds.

### 2. Observe SDK events (including errors)

Subscribe to `getEventUpdatesFromSDK` and inspect the `.error` event. The error text is available under the `error_details` key.

```swift
NetomiChat.shared.getEventUpdatesFromSDK = { event in
    guard let type = event[NCWPublicEventKeys.eventType.rawValue] as? String,
          let eventType = NCWPublicEvent(rawValue: type) else { return }

    if eventType == .error {
        let data = event[NCWPublicEventKeys.eventData.rawValue] as? [String: Any] ?? [:]
        print("SDK error:", data[NCWPublicEventKeys.errorDetails.rawValue] ?? data)
    }
}
```

### 3. Inspect launch failures

`launch` accepts an optional `errorHandler` that is invoked **only when the chat cannot be shown**. The handler receives an `NCWErrorData` value with a status code and message.

```swift
NetomiChat.shared.launch(
    jwt: nil,
    errorHandler: { error in
        print("Chat launch failed:", error)
    }
)
```

The same error is also delivered as an `.error` event through `getEventUpdatesFromSDK` with `event_sub_type` set to `launch_error`, whether or not you pass a handler. See [Events & Authentication](events-and-auth.md#launch-error-events).

> The async variants (`launchAsync` / `launchWithQueryAsync`) return `false` when the chat could not be presented at this time.

---

## 🛠 Common issues

| Symptom | Likely cause | Resolution |
| --- | --- | --- |
| Chat won't launch, or `launchAsync` returns `false` | SDK not initialized, invalid `botRefId`/`env`, or bot config could not be fetched | Pass an `errorHandler` to `initialize(...)` and to `launch` and inspect `NCWErrorData`. For example, `REQUIRED_BOT_REFERENCE_ID` or `INVALID_BOT_REFERENCE_ID` means the `botRefId` is wrong. See [Usage](usage.md#optional-handle-initialization-errors). Set log level to `.info`. |
| No bot messages arrive | Real-time connection or session not established (network/auth) | Check device connectivity. For authenticated bots, confirm the JWT flow. Watch for the `.error` event and review `.info` logs. |
| Reauthorization keeps repeating | Missing or expired JWT on `.reauthorizationSuccess` | Respond to `.reauthorizationRequest` with a **fresh, valid** JWT via `sendEventToSdk(type: .reauthorizationSuccess, jwt:)`. See [Events & Authentication](events-and-auth.md). |
| `refreshToken(jwt:)` returns `.failure` | `401`: the server rejected the new JWT. `CONVERSATION_NOT_AUTHENTICATED`: the session was started without a JWT. `MISSING_JWT`: the JWT was blank. `NO_ACTIVE_CONVERSATION`: no conversation has started yet. `SUPERSEDED`: a newer `refreshToken` call replaced this one. `SESSION_CLEARED`: the session was cleared while the refresh was in flight. `CONVERSATION_CHANGED`: the conversation changed while the token was being refreshed, so the token was not stored. `INVALID_RESPONSE`: the server accepted the token but answered without a conversation id. | For `401`, fetch a new JWT from your backend and call again. For a guest session, launch with a JWT instead. Ignore `SUPERSEDED` and `SESSION_CLEARED`. For `CONVERSATION_CHANGED`, don't retry: call `clearChatSession()` and launch again with the new JWT. Retry other failures. The stored token and conversation are kept on every failure. See [Events & Authentication](events-and-auth.md#refresh-a-jwt). |
| `sendEventToSdk(...)` throws | Missing JWT, missing/duplicate custom event name, or non-JSON payload | Handle `NetomiEventError`: provide a JWT for `.reauthorizationSuccess`, give a non-reserved `eventName` for `.custom`, and ensure `data` is JSON-serializable. |
| UI theming not applied | `update*Configuration(...)` called **after** `launch()` | Apply all theming overrides **before** `launch()`. See [UI Theming](ui-theming.md). |
| `themeMode: "auto"` (or `overrideThemeMode(.auto)`) always shows light, or always shows dark, ignoring the device's Dark Mode setting | Your app's Info.plist locks `UIUserInterfaceStyle` to a single style, so the device's actual appearance never reaches your app | Remove the `UIUserInterfaceStyle` key (or set it to `Automatic`) if you want `.auto` to track the device live. If your app intentionally supports only one appearance, use the matching explicit `themeMode`/`overrideThemeMode` instead of `.auto`. See [UI Theming](ui-theming.md#auto-requires-your-app-to-support-both-appearances). |
| Push notifications never arrive | Token not handed to the SDK, stale token, or bot not configured for push | Call `setPushToken(_:)` after `initialize(...)` and on every token refresh. See [Push Notifications](push-notifications.md). |
| Build error: duplicate or missing `Lottie` / `Mixpanel` symbols | A managed dependency was added manually, or analytics was not enabled | Remove manually added copies of managed dependencies. For analytics, add `NetomiAnalytics` (SPM) or `NetomiChatSDK/Analytics` (CocoaPods) and call `NetomiAnalyticsSupport.enable()`. See [Installation](installation.md). |
| Swift Package Manager checksum mismatch | Cached or mismatched package resolution | In Xcode, **File → Packages → Reset Package Caches**, then resolve again on the intended version tag. |
| Voice features have no audio, or conflict with your audio | Your app and the SDK are both managing `AVAudioSession` | If your app owns the audio session, call `configureAudioSession(...)`. See [Advanced](advanced.md). |
| Both CocoaPods and SPM added in one target | The SDK was integrated twice | Use **one** integration method per app target, never both. See [Installation](installation.md). |

---

## ❓ Frequently asked questions

### Installation & setup

**Which should I use, Swift Package Manager or CocoaPods?**
Swift Package Manager. CocoaPods is **no longer supported** — Netomi no longer publishes new `NetomiChatSDK` CocoaPods releases. If you're still on CocoaPods, migrate now. Use only one method per app target. See [Installation](installation.md#migrating-from-cocoapods-to-swift-package-manager).

**When is Mixpanel (analytics) included?**
Only when you opt in — add the `NetomiAnalytics` product (SPM) or the `NetomiChatSDK/Analytics` subspec (CocoaPods) and call `NetomiAnalyticsSupport.enable()`.

**When is voice/mic input included?**
Only when you opt in — add the `NetomiVoiceSTT` product (SPM). No additional code is required. Without it, voice input is simply not available in the chat widget.

**Does the SDK support both UIKit and SwiftUI?**
Yes, both are supported.

**What is the minimum iOS version?**
iOS 16 or later, built with Xcode 26+. See [Installation](installation.md).

**Which devices are supported?**
iPhone (including iPhone Duo) and iPad, in portrait and landscape, including iPad Split View, Slide Over and Stage Manager. The chat resizes with your app's window.

**On iPhone Duo or iPad, the chat appears in a small centered window with empty space around it. Why?**
The chat can only be as large as your app's window, and iOS is showing your whole app in compatibility mode. Build your app with Xcode 27.1+, support all orientations in `UISupportedInterfaceOrientations`, and remove `UIRequiresFullScreen` if it's set.

### Initialization & launch

**Do I need to call `initialize(...)` more than once?**
No. Call it once at app startup. The SDK safely ignores duplicate calls that use the same `botRefId`, `env`, and `isDynamicEnv`. Changing any of those resets state and re-initializes.

**Should I gate `launch()` behind `isInitialized(...)`?**
No. The SDK handles repeated calls and internal state. Use `isInitialized(...)` only if your app specifically needs to check the current configuration.

**When should I use `launchAsync` instead of `launch`?**
Use `launchAsync` only when your app needs to know whether the chat UI was actually shown. Otherwise prefer the fire-and-forget `launch()`.

### Authentication & users

**Is a JWT required?**
Only if your bot is configured for authenticated sessions. Otherwise pass `nil` (or omit it) for a guest session. A JWT passed to a non-authenticated bot is safely ignored. See [Events & Authentication](events-and-auth.md).

**How do I refresh a JWT before it expires?**
Call `await NetomiChat.shared.refreshToken(jwt:)` with the new token and check the returned result rather than your event listener: the call is silent and sends no events. It works only for a session started with a JWT. See [Events & Authentication](events-and-auth.md#refresh-a-jwt).

**How do I switch users or handle logout?**
Call `clearChatSession()` to end any active conversation, dismiss the chat UI if visible, and clear the stored session state. Then launch again with the new user's JWT (authenticated) or without one (guest).

**Can I attach my own user attributes?**
Yes, with `setCustomParameter(_:)` / `sendCustomParameter(name:value:)`. These are metadata only — they do not authenticate the user. Do not put secrets in custom parameters or API headers.

### Notifications & customization

**Why aren't push notifications working?**
Most often the token was not handed to the SDK, or it went stale. Call `setPushToken(_:)` after `initialize(...)` and on every refresh. See [Push Notifications](push-notifications.md).

**My theming changes don't show up. Why?**
UI customization must be applied **before** `launch()`. Changes made while the chat is already visible are not guaranteed to take effect on the current session. See [UI Theming](ui-theming.md).

**What's the difference between `theme(.light)`, `theme(.dark)`, `theme(.auto)`, and just calling `update*Configuration(...)` directly?**
Only `theme(.dark)` is actually different. There are just two override buckets: a **default** bucket and a **dark-only** bucket. The unscoped call, `theme(.light)`, and `theme(.auto)` are all equivalent — they all write to the same default bucket (`.auto` is a mode *selector* for which theme is active, not a separate bucket of overrides). `theme(.dark)` is the only one that writes to the dark-only bucket, and it only takes effect while the chat is in dark mode — any property you don't set there falls back to the default bucket. If you never call `theme(.dark)`, dark mode just reuses your default overrides, so existing integrations are unaffected. See [UI Theming](ui-theming.md#scoping-code-level-overrides-to-light-or-dark).

**My app only supports light mode (or only dark) — does that break theming?**
No. Explicit `themeMode`/`overrideThemeMode` values (`.light` or `.dark`) always force the chat to that style regardless of how your app is configured. Only `.auto` is affected — it requires your app to support both appearances (no `UIUserInterfaceStyle` lock in Info.plist), since it inherits the device's appearance rather than polling it directly. See [UI Theming](ui-theming.md#auto-requires-your-app-to-support-both-appearances).

**Can I change the chat's language?**
Localized strings are driven by your bot configuration in the Netomi Dashboard. The SDK renders the configured language; there is no separate string-override API in the app.

---

## 🆘 Still stuck?

If logging and the steps above don't resolve the issue, contact Netomi support with:

- Your SDK version and integration method (SPM or CocoaPods).
- The `botRefId` and `env` you initialize with.
- Relevant `.info`-level logs and any `.error` event `error_details`.

- 📘 [Netomi Website](https://www.netomi.com)
- 📩 [support@netomi.com](mailto:support@netomi.com)

---

### ➡️ Related

- Add the SDK to your project → **[Installation](installation.md)**
- Core launch & lifecycle → **[Usage](usage.md)**
- JWT auth and events → **[Events & Authentication](events-and-auth.md)**
- Push notification setup → **[Push Notifications](push-notifications.md)**
- Consent, privacy manifest, secrets → **[Security and access](security.md)**
- Upgrading and removed APIs → **[Migration Guide](migration.md)**
