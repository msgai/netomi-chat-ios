# AGENTS.md

Guidance for coding agents. Not published.

## What this repo is
Swift Package distribution of the Netomi iOS Chat SDK (`Package.swift`, package `NetomiChatSDK`, iOS 16+). The engine is a prebuilt binary target `NetomiCore`; `Sources/` holds thin wrappers. No tests, no CI config.

## Layout
- `Package.swift`: products `Netomi`, `NetomiAnalytics`, `NetomiVoiceSTT`; binary core URL + checksum.
- `Sources/Netomi`: `@_exported import NetomiCore` only.
- `Sources/NetomiAnalytics`: Mixpanel adapter + `NetomiAnalyticsSupport.enable()`.
- `Sources/NetomiVoiceSTT`, `Sources/NetomiVoiceSTTAutoActivator`: optional voice STT, activated by Objective-C `+load`.
- `Sources/NetomiInternal`: not declared in `Package.swift`.
- `Example/UIKIt`, `Example/SwiftUI`: sample apps.
- `NetomiChatSDK.podspec`: legacy; CocoaPods unsupported.

## Rules
- Do not edit `Package.swift` checksum/URL, Xcode projects or non-Markdown files unless the task asks.
- Keep Mixpanel / Speech SDK dependencies confined to their optional targets.
- Never write secrets or real `botRefId` values into code or docs.

## Docs
- Landing page: `README.md` (frontmatter + required H2s in the Netomi Repo Docs Standard order).
- `docs/`: `getting-started.md`, `architecture.md`, `configuration.md`, `deployment.md`, `testing.md`, `contributing.md`, `integration.md` (library lifecycle API + index), `security.md`, `runbook.md` (troubleshooting/FAQ).
- Extra topic guides, linked from `docs/integration.md` and `docs/architecture.md`: `ui-theming.md`, `push-notifications.md`, `events-and-auth.md`, `advanced.md`, `migration.md`.
- Every `docs/` page needs the six-field frontmatter; names are lowercase-hyphenated. No `docs/api.md`, `events.md`, `data-model.md` (not applicable: SDK has no HTTP service, broker or DB).
- `docs/changelog/` (if it appears) is maintained elsewhere: never touch it.
