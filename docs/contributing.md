---
title: Contributing
summary: How to change the Netomi iOS Chat SDK package and its documentation.
owner: Netomi Mobile SDK Team
status: active
type: library
lastReviewed: 2026-05-20
---

# Contributing

1. Read [Architecture](architecture.md). Most behavior lives in the prebuilt `NetomiCore` binary; this repo holds wrappers (`Sources/`), the manifest (`Package.swift`) and example apps.
2. Keep the dependency boundary: only `NetomiAnalytics` may depend on Mixpanel and only `NetomiVoiceSTT` on the Speech SDK. `Netomi` and `NetomiCore` must not reference them.
3. Keep optional modules free of public API where possible (voice has none by design).
4. Verify with an example app ([Testing](testing.md)), including a Release build for module changes.
5. If you change versions or the binary, follow [Deployment and release](deployment.md).
6. Never commit secrets (`botRefId` values in examples stay placeholders); `.gitignore` already excludes `.env*`, `.netrc`, Pods and build output.
7. Docs live in `README.md` and `docs/`; file names under `docs/` are lowercase-hyphenated, every page has the six-field frontmatter, and each fact lives in one page. Update the relevant guide when public API behavior changes.

Help: see Owner and getting help in the [README](../README.md#owner-and-getting-help).
