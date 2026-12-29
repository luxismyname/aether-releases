# AETHER Ecosystem Releases & Artifact Distribution Hub

> **Official public release channel** for the AETHER ecosystem (`luxismyname/aether-releases`) — distributing signed Android APKs, iOS/iPadOS IPAs, and shared `:aether-ui` AAR library artifacts.  
> **Canonical Android Distribution Docs:** [`docs/ANDROID_DOCS.md`](docs/ANDROID_DOCS.md)

---

## Latest Shipped Releases

| Product | Latest Tag | Platform & Artifacts | Source Repository |
| :--- | :--- | :--- | :--- |
| **AETHER (Play TV & Mobile)** | [`aether-v2.0.17`](https://github.com/luxismyname/aether-releases/releases/tag/aether-v2.0.17) | `AETHER-v2.0.17.apk` (Android Phone / Foldable / Tablet / TV)<br/>`AETHER-iOS-v2.0.17.ipa` (iOS / iPadOS via SideStore) | [`luxismyname/alexon-play-tv`](https://github.com/luxismyname/alexon-play-tv) |
| **AETHER Unified Studio & `:aether-ui`** | [`studio-v2.0.3`](https://github.com/luxismyname/aether-releases/releases/tag/studio-v2.0.3) | `AetherUnifiedStudio-v2.0.3.apk` (Design Showcase App)<br/>`aether-ui-v2.0.3.aar` (Shared Compose Design Library) | [`luxismyname/aether-unified-studio`](https://github.com/luxismyname/aether-unified-studio) |
| **AETHER Store** | `store-v1.0.0` *(upcoming)* | `AetherStore-v1.0.0.apk` (Personal Ecosystem App Store) | [`luxismyname/aether-store`](https://github.com/luxismyname/aether-store) |
| **AETHER Drop** | `drop-v1.0.0` *(upcoming)* | `AetherDrop-v1.0.0.apk` (LAN Radar & Web QR Transfer) | [`luxismyname/aether-drop`](https://github.com/luxismyname/aether-drop) |

---

## Dynamic Store Catalog (`apps.json`)

[`apps.json`](apps.json) is the canonical manifest consumed by **AETHER Store** to discover all current and future ecosystem apps dynamically without requiring a Store app update. Adding a new entry to `apps.json` and publishing a matching tag automatically makes the app appear in AETHER Store with SHA-256 APK v3 signing verification.

---

## Tagging & Asset Naming Convention

This repository separates release streams by tag prefix so both **AETHER Store**, in-app OTA updaters, and CI pipelines resolve the exact artifact deterministically:

| Stream | Source Repo Tag | Public Release Tag | Published Assets |
| :--- | :--- | :--- | :--- |
| **AETHER Play TV** | `vX.Y.Z` on `alexon-play-tv` | `aether-vX.Y.Z` | `AETHER-vX.Y.Z.apk`, `AETHER-iOS-vX.Y.Z.ipa` |
| **AETHER Unified Studio** | `vX.Y.Z` on `aether-unified-studio` | `studio-vX.Y.Z` | `AetherUnifiedStudio-vX.Y.Z.apk`, `aether-ui-vX.Y.Z.aar` |
| **AETHER Store** | `vX.Y.Z` on `aether-store` | `store-vX.Y.Z` | `AetherStore-vX.Y.Z.apk` |
| **AETHER Drop** | `vX.Y.Z` on `aether-drop` | `drop-vX.Y.Z` | `AetherDrop-vX.Y.Z.apk` |

> **Release Order Rule:** Because consumer apps download `aether-ui-v<ver>.aar` from `studio-v<ver>`, always publish `studio-v<ver>` first and confirm `aether-ui-v<ver>.aar` is live before tagging consumer apps.

---

## Installation Guide

### Android Phone, Foldable, Tablet & Android TV
1. Download the latest `AETHER-v*.apk` (or `AetherUnifiedStudio-v*.apk`) from the [Releases](https://github.com/luxismyname/aether-releases/releases) page.
2. Enable **Install unknown apps** for your browser/file manager (or install over ADB: `adb install -r AETHER-v2.0.14.apk`).
3. Once installed, in-app OTA updates verify the GitHub release URL path, enforce a strict 200 MB ceiling, and match the installed package name, `longVersionCode`, and **SHA-256 signing certificate** before launching the system installer.

### iOS & iPadOS (SideStore / AltStore)
1. Download `AETHER-iOS-v*.ipa` from the matching `aether-v*` release.
2. Import and sign with **SideStore** (or AltStore) on iOS / iPadOS 17+.

---

## Ecosystem Documentation Map

| Repository | Canonical Android Docs | Additional Specifications |
| :--- | :--- | :--- |
| **`aether-releases`** *(this repo)* | [`docs/ANDROID_DOCS.md`](docs/ANDROID_DOCS.md) | Artifact layout, CI `mavenLocal()` AAR contract, OTA verification rules |
| **`aether-unified-studio`** | [`docs/ANDROID_DOCS.md`](https://github.com/luxismyname/aether-unified-studio/blob/main/docs/ANDROID_DOCS.md) | [`AETHER_DESIGN_PHILOSOPHY.md`](https://github.com/luxismyname/aether-unified-studio/blob/main/docs/AETHER_DESIGN_PHILOSOPHY.md), [`AETHER_ANDROID_COMPONENTS.md`](https://github.com/luxismyname/aether-unified-studio/blob/main/docs/AETHER_ANDROID_COMPONENTS.md) |
| **`alexon-play-tv`** | [`docs/ANDROID_DOCS.md`](https://github.com/luxismyname/alexon-play-tv/blob/main/docs/ANDROID_DOCS.md) | [`AETHER_PLAY_TV_INTERACTION_SPEC.md`](https://github.com/luxismyname/alexon-play-tv/blob/main/docs/AETHER_PLAY_TV_INTERACTION_SPEC.md), [`PROJECT_PLAN.md`](https://github.com/luxismyname/alexon-play-tv/blob/main/docs/PROJECT_PLAN.md), [`PROGRESS.md`](https://github.com/luxismyname/alexon-play-tv/blob/main/docs/PROGRESS.md) |
