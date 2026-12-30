# AETHER Ecosystem Releases & Static Maven Distribution Hub

> **Official public release & Static Maven channel** for the **AETHER 2027 Flagship Ecosystem** (`luxismyname/aether-releases`) — distributing signed Android APKs (APK Signature Scheme v2 + v3), iOS/iPadOS IPAs, shared **`:aether-ui`** & **`:aether-security`** Maven libraries, and the dynamic **`apps.json`** catalog for **AETHER Store**.  
> **Canonical Android Distribution Docs:** [`docs/ANDROID_DOCS.md`](docs/ANDROID_DOCS.md)

---

## Latest Shipped Releases (2027 Flagship)

| Product | Latest Release | Platform & Artifacts | Source Repository |
| :--- | :--- | :--- | :--- |
| **AETHER Security SDK (`:aether-security`)** | [`security-v1.1.1`](https://github.com/luxismyname/aether-releases/releases/tag/security-v1.1.1) | `aether-security-v1.1.1.aar`<br/>Static Maven: `com.aether.security:aether-security:1.1.1` | [`luxismyname/aether-security`](https://github.com/luxismyname/aether-security) |
| **AETHER Unified Studio & `:aether-ui`** | [`studio-v2.2.0`](https://github.com/luxismyname/aether-releases/releases/tag/studio-v2.2.0) | `AetherUnifiedStudio-v2.2.0.apk` (Design Showcase App)<br/>`aether-ui-v2.2.0.aar` (`Modifier.Node` 120Hz + Baseline Profile)<br/>Static Maven: `com.aether.studio:aether-ui:2.2.0` | [`luxismyname/aether-unified-studio`](https://github.com/luxismyname/aether-unified-studio) |
| **AETHER Play TV & Mobile** | [`aether-v2.2.0`](https://github.com/luxismyname/aether-releases/releases/tag/aether-v2.2.0) | `AETHER-v2.2.0.apk` (Android Phone / Foldable / Tablet / TV)<br/>`AETHER-iOS-v2.2.0.ipa` (iOS / iPadOS via SideStore) | [`luxismyname/alexon-play-tv`](https://github.com/luxismyname/alexon-play-tv) |
| **AETHER Store** | [`store-v1.1.0`](https://github.com/luxismyname/aether-releases/releases/tag/store-v1.1.0) | `AetherStore-v1.1.0.apk` (Personal App Store, Smart Storage & Signed OTA Hub) | [`luxismyname/aether-store`](https://github.com/luxismyname/aether-store) |
| **AETHER Drop** | [`drop-v1.1.0`](https://github.com/luxismyname/aether-releases/releases/tag/drop-v1.1.0) | `AetherDrop-v1.1.0.apk` (Hardened LAN Radar, HTTP 206 Resume & Web QR) | [`luxismyname/aether-drop`](https://github.com/luxismyname/aether-drop) |

---

## Static Maven Repository (`maven/`)

This repository hosts a standard Gradle-compatible **Static Maven repository** under [`maven/`](maven/) so any Android project (CI runners or standalone local checkouts) resolves `:aether-ui` and `:aether-security` directly with full `.pom`, Gradle `.module` metadata, `-sources.jar`, and MD5/SHA1/SHA256/SHA512 checksums — zero private tokens or multi-repo cloning required.

```kotlin
// settings.gradle.kts
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        maven {
            name = "AetherStaticMaven"
            url = uri("https://raw.githubusercontent.com/luxismyname/aether-releases/main/maven")
            content {
                includeGroup("com.aether.studio")
                includeGroup("com.aether.security")
            }
        }
    }
}
```

```kotlin
// app/build.gradle.kts
dependencies {
    implementation("com.aether.studio:aether-ui:2.2.0")
    implementation("com.aether.security:aether-security:1.1.1")
}
```

---

## Dynamic Store Catalog (`apps.json`) & Signing Verification

[`apps.json`](apps.json) is the canonical manifest consumed by **AETHER Store** to discover all ecosystem apps dynamically without requiring a Store app update. Every APK is signed with **APK Signature Scheme v2 + v3** (v1 JAR legacy disabled), verified in GitHub Actions via `apksigner verify --print-certs`, and verified on-device via `AetherApkVerifier` (`:aether-security:1.1.1`) against its pinned public SHA-256 certificate fingerprint:

| App Stream | Public Certificate SHA-256 Fingerprint |
| :--- | :--- |
| **AETHER Play TV** (`com.alexon.aether`) | `74:5D:40:6C:B4:64:DD:2D:C2:09:72:14:13:CC:09:B5:51:AF:EB:3F:43:FE:F2:A8:D0:C1:90:79:E0:69:91:A7` |
| **AETHER Unified Studio** (`com.aether.studio`) | `6A:70:0A:B1:9E:50:77:CD:3E:85:9B:9C:9A:EA:29:A9:0C:24:45:55:84:5E:8D:1C:21:63:4B:D6:D6:53:A9:84` |
| **AETHER Store** (`com.aether.store`) • **AETHER Drop** (`com.aether.drop`) & future 2027+ apps | `C1:8C:A5:93:CD:19:40:70:7C:3D:44:F6:85:68:60:01:66:2F:74:3C:30:A6:89:74:47:5F:CF:97:13:B6:26:E7` |

---

## Tagging & Release Ordering Convention

Release streams are separated by tag prefix so **AETHER Store**, in-app OTA updaters, and CI pipelines resolve artifacts deterministically:

| Order | Stream | Source Repo Tag | Public Release Tag | Published Assets |
| :---: | :--- | :--- | :--- | :--- |
| **1** | **AETHER Security SDK** | `vX.Y.Z` on `aether-security` | `security-vX.Y.Z` | `aether-security-vX.Y.Z.aar` + `maven/com/aether/security/...` |
| **2** | **AETHER Unified Studio** | `vX.Y.Z` on `aether-unified-studio` | `studio-vX.Y.Z` | `AetherUnifiedStudio-vX.Y.Z.apk`, `aether-ui-vX.Y.Z.aar` + `maven/com/aether/studio/...` |
| **3** | **AETHER Play TV** | `vX.Y.Z` on `alexon-play-tv` | `aether-vX.Y.Z` | `AETHER-vX.Y.Z.apk`, `AETHER-iOS-vX.Y.Z.ipa` |
| **3** | **AETHER Store** | `vX.Y.Z` on `aether-store` | `store-vX.Y.Z` | `AetherStore-vX.Y.Z.apk` |
| **3** | **AETHER Drop** | `vX.Y.Z` on `aether-drop` | `drop-vX.Y.Z` | `AetherDrop-vX.Y.Z.apk` |

> **Release Order Rule:** Always publish **`security-v*`** first, **`studio-v*`** second (and confirm both Static Maven publications are committed under `maven/`), then tag consumer apps (`aether-store`, `aether-drop`, `alexon-play-tv`) in parallel.

---

## Installation Guide

### Recommended: Install via AETHER Store (Android Phone, Foldable, Tablet & Android TV)
1. Download [`AetherStore-v1.1.0.apk`](https://github.com/luxismyname/aether-releases/releases/tag/store-v1.1.0) from the [Releases](https://github.com/luxismyname/aether-releases/releases) page (or install via ADB: `adb install -r AetherStore-v1.1.0.apk`).
2. Open **AETHER Store** to browse, install, update, or push-install **AETHER Play TV**, **AETHER Unified Studio**, and **AETHER Drop** onto nearby Android TVs with automatic SHA-256 APK v3 verification.

### Direct APK Install & iOS / iPadOS (SideStore)
- **Android:** Enable **Install unknown apps** and install any signed APK from [Releases](https://github.com/luxismyname/aether-releases/releases). All in-app OTA updaters verify HTTPS origin, redirect allowlists, 250 MB size ceiling, `packageName`, `longVersionCode`, and constant-time SHA-256 certificate match via `:aether-security:1.1.1`.
- **iOS / iPadOS:** Download `AETHER-iOS-v*.ipa` from the matching `aether-v*` release and sign with **SideStore** (iOS / iPadOS 17+).

---

## Ecosystem Documentation Map

| Repository | Canonical Android Docs | Role |
| :--- | :--- | :--- |
| **`aether-releases`** *(this repo)* | [`docs/ANDROID_DOCS.md`](docs/ANDROID_DOCS.md) | Public releases hub, Static Maven (`maven/`), `apps.json` catalog, OTA trust contract |
| **`aether-security`** | [`docs/ANDROID_DOCS.md`](https://github.com/luxismyname/aether-security/blob/main/docs/ANDROID_DOCS.md) | Shared `:aether-security` SDK (Keystore, Biometric Class 3 Vault, APK Trust, File/LAN/IPC) |
| **`aether-unified-studio`** | [`docs/ANDROID_DOCS.md`](https://github.com/luxismyname/aether-unified-studio/blob/main/docs/ANDROID_DOCS.md) | Shared `:aether-ui` Compose Adaptive UI kit (One UI, iOS 27 Liquid Glass, Material 3) |
| **`aether-store`** | [`docs/ANDROID_DOCS.md`](https://github.com/luxismyname/aether-store/blob/main/docs/ANDROID_DOCS.md) | Personal App Store, WorkManager updater, Live Updates & Store-to-TV Push |
| **`aether-drop`** | [`docs/ANDROID_DOCS.md`](https://github.com/luxismyname/aether-drop/blob/main/docs/ANDROID_DOCS.md) | Spatial LAN Radar, HTTP 206 4K Resume, QS Tile & Zero-Install Web QR Portal |
| **`alexon-play-tv`** | [`docs/ANDROID_DOCS.md`](https://github.com/luxismyname/alexon-play-tv/blob/main/docs/ANDROID_DOCS.md) | 4K HDR Google Drive Cinema, Biometric Privacy Lock, Continuity & On-Device AI |
