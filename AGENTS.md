# AGENTS.md

Guidance for coding agents working in this repo. Not published.

## What this repo is
Swift Package (`Package.swift`, tools 5.9, iOS 16) distributing the Netomi iOS Chat SDK. The core is a prebuilt binary (`NetomiCore` xcframework fetched from a GitHub release); this repo holds only thin wrapper targets and example apps. There is no core source to edit here.

## Layout
- `Package.swift` – products `Netomi`, `NetomiAnalytics`, `NetomiVoiceSTT`; binary target `NetomiCore` pinned by URL + checksum.
- `Sources/Netomi/Netomi.swift` – `@_exported import NetomiCore` only.
- `Sources/NetomiAnalytics/` – `NetomiAnalyticsSupport.enable()` and the Mixpanel adapter.
- `Sources/NetomiVoiceSTT/` + `Sources/NetomiVoiceSTTAutoActivator/` – optional Azure speech-to-text, auto-registered via Objective-C `+load`.
- `Sources/NetomiInternal/` – not declared as a target in `Package.swift`.
- `NetomiChatSDK.podspec` – legacy CocoaPods spec (frozen at 1.32.6; CocoaPods is no longer supported).
- `Example/UIKIt`, `Example/SwiftUI` – sample apps consuming the package from GitHub.

## Docs map
- Landing page: `README.md` (Netomi Repo Docs Standard; frontmatter on every `docs/` page).
- Canonical pages in `docs/`: `getting-started.md`, `architecture.md`, `configuration.md`, `deployment.md`, `testing.md`, `contributing.md`, `integration.md`, `security.md`, `runbook.md`.
- Extra guides (linked from `README.md` Architecture and `docs/integration.md`): `ui-theming.md`, `push-notifications.md`, `events-and-auth.md`, `advanced.md`, `migration.md`.
- `docs/changelog/` (if present) is maintained elsewhere; never edit it.
- File names under `docs/` are lowercase-hyphenated.

## Rules
- Only edit Markdown unless the task says otherwise; never put secrets/tokens in docs.
- Public API names in docs (`NetomiChat`, `NCW*` types) come from the binary framework, which is not in this repo; do not document API you cannot verify from existing docs, examples or wrappers.
- When bumping a release, `Package.swift` `binaryTarget` URL and checksum, and version strings in docs (`2.5.0`), must change together.
- No automated tests exist; do not claim any.
