---
title: Runbook
summary: Debugging guidance, common integration issues and FAQ for the Netomi iOS Chat SDK.
owner: Netomi Mobile SDK Team
status: active
type: library
lastReviewed: 2026-05-20
---

# Runbook

Something not working? Turn on logging and observe SDK events first; they explain most issues.

## Debugging

### 1. Enable logging (debug builds only)

```swift
#if DEBUG
NetomiChat.shared.setupLogging(level: .info)
#endif
```

Levels: `.none` (default, use in production), `.error` (public error logs), `.info` (info + error). See [Advanced](advanced.md).

### 2. Observe SDK events

Subscribe to `getEventUpdatesFromSDK` and inspect the `.error` event; the text is under `error_details`.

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

### 3. Inspect initialization and launch failures

Pass an `errorHandler` to `initialize(...)` and `launch(...)`; each receives an `NCWErrorData`. Both failures are also delivered as `.error` events with `event_sub_type` `initialization_error` / `launch_error`. See [Integration guide](integration.md#optional-handle-initialization-errors) and [Events and authentication](events-and-auth.md#launch-error-events). `launchAsync` / `launchWithQueryAsync` return `false` when the chat could not be presented.

## Common issues

| Symptom | Likely cause | Resolution |
| --- | --- | --- |
| Chat won't launch, or `launchAsync` returns `false` | Not initialized, invalid `botRefId`/`env`, or bot config could not be fetched | Pass `errorHandler`s and inspect `NCWErrorData` (`REQUIRED_BOT_REFERENCE_ID` / `INVALID_BOT_REFERENCE_ID` mean a wrong `botRefId`). Set log level `.info`. |
| No bot messages arrive | Real-time connection or session not established | Check connectivity; for authenticated bots confirm the JWT flow; watch `.error` events and `.info` logs. |
| Reauthorization keeps repeating | Missing or expired JWT on `.reauthorizationSuccess` | Respond to `.reauthorizationRequest` with a fresh JWT via `sendEventToSdk(type: .reauthorizationSuccess, jwt:)`. See [Events and authentication](events-and-auth.md). |
| `sendEventToSdk(...)` throws | Missing JWT, missing/reserved custom event name, or non-JSON payload | Handle `NetomiEventError`: JWT for `.reauthorizationSuccess`, non-reserved `eventName` for `.custom`, JSON-serializable `data`. |
| UI theming not applied | `update*Configuration(...)` called after `launch()` | Apply overrides before `launch()`. See [UI theming](ui-theming.md). |
| `themeMode: "auto"` / `overrideThemeMode(.auto)` ignores device Dark Mode | App's Info.plist locks `UIUserInterfaceStyle` | Remove the key (or set `Automatic`), or use an explicit `.light`/`.dark` mode. See [UI theming](ui-theming.md#auto-requires-your-app-to-support-both-appearances). |
| Push notifications never arrive | Token not handed to the SDK, stale token, or bot not configured for push | Call `setPushToken(_:)` after `initialize(...)` and on every refresh. See [Push notifications](push-notifications.md). |
| Duplicate or missing `Lottie` / `Mixpanel` symbols | Managed dependency added manually, or analytics not enabled | Remove manual copies. For analytics add `NetomiAnalytics` and call `NetomiAnalyticsSupport.enable()`. See [Getting started](getting-started.md). |
| SPM checksum mismatch | Cached or mismatched package resolution | Xcode **File > Packages > Reset Package Caches**, resolve again on the intended tag. |
| Voice has no audio / conflicts with your audio | App and SDK both manage `AVAudioSession` | Call `configureAudioSession(...)`. See [Advanced](advanced.md). |
| Mic control missing | `NetomiVoiceSTT` product not linked | Add the `NetomiVoiceSTT` product. |
| CocoaPods and SPM both in one target | SDK integrated twice | Use one method only (SPM). See [Getting started](getting-started.md#migrating-from-cocoapods-to-spm). |
| Chat shows in a small centered window on iPhone Duo / iPad | iOS compatibility mode | Build with Xcode 27.1+, support all orientations, remove `UIRequiresFullScreen`. |

## FAQ

- **Initialize more than once?** No. Same `botRefId`/`env`/`isDynamicEnv` is ignored; changing any resets state.
- **Gate `launch()` behind `isInitialized(...)`?** No.
- **`launch` vs `launchAsync`?** Use `launchAsync` only when you must know whether the UI was shown.
- **Is a JWT required?** Only for bots configured for authenticated sessions; otherwise pass `nil`. A JWT passed to a non-authenticated bot is ignored.
- **Switch users / logout?** `clearChatSession()`, then launch again with the new JWT or none.
- **Own user attributes?** `setCustomParameter(_:)` / `sendCustomParameter(name:value:)`: metadata only, no secrets.
- **`theme(.light)` vs `theme(.dark)` vs unscoped `update*Configuration`?** Only `theme(.dark)` writes to the separate dark-only bucket; the unscoped call, `.light` and `.auto` share the default bucket. See [UI theming](ui-theming.md#scoping-code-level-overrides-to-light-or-dark).
- **App supports only one appearance?** Explicit `.light`/`.dark` modes always work; only `.auto` needs both appearances.
- **Chat language?** Driven by the bot configuration in the Netomi Dashboard; there is no string-override API.
- **Supported devices / iOS?** iPhone (including Duo) and iPad, portrait and landscape, Split View, Slide Over, Stage Manager; iOS 16+, Xcode 26+.

## Still stuck?

Contact support@netomi.com with: SDK version and integration method, the `botRefId` and `env` you initialize with, `.info` logs and any `.error` event `error_details`.
