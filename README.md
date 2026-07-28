# Atelier — Releases

Signed & notarized macOS builds of **Atelier** — a native canvas for coding agents.

## Download

**Latest:** https://github.com/juanmahidalgo/atelier-releases/releases/latest/download/Atelier.dmg

Open the `.dmg`, drag **Atelier** to Applications, and launch. Your 14-day trial starts automatically.

## What's here

This repository holds only the distributable artifacts — the app's source is private.

- `Atelier.dmg` — the drag-install disk image (per release).
- `appcast.xml` — the [Sparkle](https://sparkle-project.org) auto-update feed; installed copies update themselves from it.

Releases are cut by the `make release` pipeline (see the main repo's `RELEASE.md`).
