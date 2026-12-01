---
title: Operations and troubleshooting
summary: Debugging steps, common integration issues and FAQ for the Netomi iOS Chat SDK.
owner: Netomi Mobile SDK Team
status: active
type: library
lastReviewed: 2026-05-01
---

# Operations and troubleshooting

[← Back to README](../README.md)

## Debugging

1. **Enable logging (debug builds only):**

   ```swift
   #if DEBUG
   NetomiChat.shared.setupLogging(level: .info)
   #endif
   ```

   Levels: `.none` (default, production), `.error` (public error logs), `.info` (info + error).

2. **Observe `.error` events** via `getEventUpdatesFromSDK`; text is under `error_details`.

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

3. **Inspect failures.** Pass an `errorHandler` to `initialize(...)` and `launch(...)`; both also emit `.error` events (`event_sub_type` `initialization_error` / `launch_error`, see [Events & Authentication](events-and-auth.md#launch-error-events)). `launchAsync` / `launchWithQueryAsync` return `false` when the chat could not be presented.

## Common issues

| Symptom | Likely cause | Resolution |
| --- | --- | --- |
| Chat won't launch, or `launchAsync` returns `false` | Not initialised, invalid `botRefId`/`env`, or bot config fetch failed | Add `errorHandler`s and inspect the error (`REQUIRED_BOT_REFERENCE_ID` / `INVALID_BOT_REFERENCE_ID` mean a wrong `botRefId`; [table](integration.md#optional-handle-initialization-errors)). Set log level `.info`. |
| No bot messages arrive | Real-time connection or session not established | Check connectivity; for authenticated bots confirm the JWT flow; watch for `.error` and `.info` logs. |
| Reauthorization keeps repeating | Missing/expired JWT on `.reauthorizationSuccess` | Respond with a fresh JWT via `sendEventToSdk(type: .reauthorizationSuccess, jwt:)` ([guide](events-and-auth.md)). |
| `sendEventToSdk(...)` throws | Missing JWT, missing/duplicate custom event name, or non-JSON payload | Handle `NetomiEventError`: JWT for `.reauthorizationSuccess`, non-reserved `eventName` for `.custom`, JSON-serializable `data`. |
| Theming not applied | `update*Configuration(...)` called after `launch()` | Apply overrides before `launch()` ([UI Theming](ui-theming.md)). |
| `auto` theme ignores device Dark Mode | Info.plist locks `UIUserInterfaceStyle` | Remove the key (or set `Automatic`), or use an explicit `light`/`dark` mode ([details](ui-theming.md#auto-requires-your-app-to-support-both-appearances)). |
| Push notifications never arrive | Token not given to SDK, stale, or bot not configured for push | Call `setPushToken(_:)` after `initialize(...)` and on every refresh ([guide](push-notifications.md)). |
| Duplicate/missing `Lottie` / `Mixpanel` symbols | Managed dependency added manually, or analytics not enabled | Remove manual copies; for analytics add `NetomiAnalytics` and call `NetomiAnalyticsSupport.enable()` ([Getting started](getting-started.md)). |
| SPM checksum mismatch | Cached/mismatched package resolution | Xcode **File → Packages → Reset Package Caches**, resolve again on the intended tag. |
| Voice has no audio or conflicts with your audio | App and SDK both manage `AVAudioSession` | Use `configureAudioSession(...)` ([Advanced](advanced.md)). |
| Voice mic control missing | `NetomiVoiceSTT` not linked | Add the product; no code is needed. |
| Both CocoaPods and SPM in one target | SDK integrated twice | Use one method per target ([Getting started](getting-started.md)). |
| Chat shown in a small centered window on iPhone Duo/iPad | App runs in compatibility mode | Build with Xcode 27.1+, support all orientations, remove `UIRequiresFullScreen`. |

## FAQ

**SPM or CocoaPods?** SPM only; CocoaPods is no longer supported ([migration](getting-started.md#migrating-from-cocoapods-to-swift-package-manager)).

**When are analytics / voice included?** Only when you add `NetomiAnalytics` (plus `NetomiAnalyticsSupport.enable()`) or `NetomiVoiceSTT`.

**Minimum iOS / Xcode?** iOS 16, Xcode 26+. UIKit and SwiftUI; iPhone (incl. Duo) and iPad (Split View, Slide Over, Stage Manager).

**Call `initialize(...)` more than once?** No; duplicates with identical values are ignored, changed values reset state. Don't gate `launch()` on `isInitialized(...)`.

**`launchAsync` vs `launch`?** Use `launchAsync` only when you need to know if the UI was shown.

**Is a JWT required?** Only for bots configured for authenticated sessions; otherwise pass `nil`. A JWT passed to a non-authenticated bot is ignored ([guide](events-and-auth.md)).

**Switch users / logout?** `clearChatSession()`, then launch with the new JWT or none.

**Own user attributes?** `setCustomParameter(_:)` / `sendCustomParameter(name:value:)`: metadata only, no secrets.

**`theme(.light)` vs `theme(.dark)` vs unscoped `update*Configuration`?** Only `theme(.dark)` writes to a separate dark-only bucket; the unscoped form, `theme(.light)` and `theme(.auto)` write to the same default bucket. Unset dark properties fall back to the default bucket ([details](ui-theming.md#scoping-code-level-overrides-to-light-or-dark)).

**App supports only light or dark?** Explicit `light`/`dark` modes always work; only `auto` needs both appearances.

**Change the chat language?** Strings come from the bot configuration in the Netomi Dashboard; there is no in-app string-override API.

## Still stuck?

Contact [support@netomi.com](mailto:support@netomi.com) with your SDK version and integration method, the `botRefId` and `env`, `.info` logs and any `.error` `error_details`.
