---
title: Contributing
summary: How to change the package wrappers, example apps and documentation.
owner: Netomi Mobile SDK Team
status: active
type: library
lastReviewed: 2026-05-01
---

# Contributing

[← Back to README](../README.md)

## Where changes go

| Change | Location |
| --- | --- |
| New/changed product or dependency | `Package.swift` (keep optional deps confined to their own target) |
| Analytics provider wiring | `Sources/NetomiAnalytics/` |
| Voice/STT wiring | `Sources/NetomiVoiceSTT/`, `Sources/NetomiVoiceSTTAutoActivator/` |
| Sample code | `Example/UIKIt`, `Example/SwiftUI` |
| Docs | `README.md` and `docs/` |

Core SDK behaviour and public API are in the closed `NetomiCore` binary and cannot be changed here. Read [Architecture](architecture.md) first.

## Guidelines

- Keep `Netomi` free of optional dependencies; `Netomi` alone must not link Mixpanel or the Speech SDK.
- Do not add public API to `NetomiVoiceSTT`; it activates automatically.
- Never commit credentials; example apps use placeholder `botRefId` values.
- Verify by building the examples ([Testing](testing.md)).
- Docs: one topic per page, lowercase-hyphenated file names under `docs/`, six-field frontmatter on every page. Update `AGENTS.md` if you add doc folders.
- Releases: see [Deployment](deployment.md).
