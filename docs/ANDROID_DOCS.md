# AETHER Releases (`aether-releases`) — Android Distribution & Artifact Docs

> **Current Shipped Versions:** `aether-v2.0.14` (AETHER Play TV) • `studio-v1.5.0` (AETHER Unified Studio + `:aether-ui:1.5.0`)  
> **Repository Role:** Public GitHub Releases binary distribution hub for APKs, IPAs, and the shared `:aether-ui` Android Library AAR.

---

## 1. Ecosystem Release Pipeline

```mermaid
flowchart LR
    STUDIO["aether-unified-studio<br/>git tag v1.5.0"] -->|".github/workflows/release.yml"| REL_S["aether-releases<br/>tag: studio-v1.5.0<br/>AetherUnifiedStudio-v1.5.0.apk<br/>aether-ui-v1.5.0.aar"]
    REL_S -->|"curl -> ~/.m2 mavenLocal()"| PLAY["alexon-play-tv<br/>git tag v2.0.14"]
    PLAY -->|".github/workflows/release.yml"| REL_P["aether-releases<br/>tag: aether-v2.0.14<br/>AETHER-v2.0.14.apk<br/>AETHER-iOS-v2.0.14.ipa"]
    REL_S -->|"StudioUpdateManager (OTA)"| STUDIO_APP["AETHER Unified Studio App"]
    REL_P -->|"AppUpdateManager (OTA)"| PLAY_APP["AETHER Play TV & Mobile App"]
```

---

## 2. Shared `:aether-ui` AAR Distribution Contract (CI `mavenLocal()`)

Because `luxismyname/aether-unified-studio` is a private source repository, `alexon-play-tv` GitHub Actions resolves `com.aether.studio:aether-ui:<ver>` from this public repository without requiring a cross-repo Personal Access Token:

1. `aether-unified-studio/.github/workflows/release.yml` runs `./gradlew :aether-ui:assembleRelease :app:assembleRelease` and uploads `aether-ui-v<ver>.aar` under release tag `studio-v<ver>`.
2. `alexon-play-tv/.github/workflows/release.yml` parses `com.aether.studio:aether-ui:<ver>` from `app/build.gradle.kts` and installs it into `~/.m2`:

```text
~/.m2/repository/com/aether/studio/aether-ui/<ver>/
├── aether-ui-<ver>.aar   # Downloaded from releases/download/studio-v<ver>/aether-ui-v<ver>.aar
└── aether-ui-<ver>.pom   # Minimal packaging=aar stub POM
```

### Transitive Dependency Rule for Stub POM
Because the CI-generated `.pom` is a minimal stub (without transitive dependency declarations), any consumer app that relies on `:aether-ui`'s Haze blur APIs **must explicitly declare** `dev.chrisbanes.haze:haze:1.1.1` (alongside Compose BOM `2024.10.01`, Material 3, and Material Icons Extended) in its own `app/build.gradle.kts`.

---

## 3. In-App OTA Security Contract

Both Android apps (`AppUpdateManager` in `alexon-play-tv` and `StudioUpdateManager` in `aether-unified-studio`) query the GitHub Releases API of `luxismyname/aether-releases` and enforce identical APK integrity checks before invoking `ACTION_INSTALL_PACKAGE`:

| Security Control | Requirement |
| :--- | :--- |
| **Tag Filtering** | `alexon-play-tv` filters `aether-v*` (`AETHER-v*.apk`); `aether-unified-studio` filters `studio-v*` (`AetherUnifiedStudio-v*.apk`). |
| **URL & Redirect Guard** | Rejects non-HTTPS URLs, enforces host `github.com` / path `/luxismyname/aether-releases/releases/download/`, and disables blind auto-redirects (validates redirect targets). |
| **Download Ceiling** | Hard 200 MB stream cap to prevent storage exhaustion. |
| **APK Package & Version Verification** | Confirms downloaded APK `packageName` matches the running app (`com.alexon.aether` or `com.aether.studio`) and `longVersionCode` is strictly greater than installed version. |
| **SHA-256 Signing Certificate Pinning** | Computes SHA-256 digest of the downloaded APK's signing certificate (`PackageManager.GET_SIGNING_CERTIFICATES`) and verifies exact equality with the currently installed app signature before opening `FileProvider` install intent. |

---

## 4. Release Ordering Checklist

Before pushing any production tag:
1. **Studio / `:aether-ui` first (if UI library changed):**
   - Merge feature PR into `luxismyname/aether-unified-studio` `main`.
   - Tag `v<X.Y.Z>` → verify `studio-v<X.Y.Z>` release appears here with both `AetherUnifiedStudio-v<X.Y.Z>.apk` and `aether-ui-v<X.Y.Z>.aar`.
2. **AETHER Play TV second:**
   - Ensure `alexon-play-tv/app/build.gradle.kts` pins `com.aether.studio:aether-ui:<X.Y.Z>` matching the published `studio-v<X.Y.Z>` AAR.
   - Merge feature PR into `luxismyname/alexon-play-tv` `main`.
   - Tag `v<A.B.C>` → verify `aether-v<A.B.C>` release appears here with `AETHER-v<A.B.C>.apk` and `AETHER-iOS-v<A.B.C>.ipa`.

---

## 5. Cross-Repository Documentation Map

- **AETHER Unified Studio (`:aether-ui`):** [`luxismyname/aether-unified-studio/docs/ANDROID_DOCS.md`](https://github.com/luxismyname/aether-unified-studio/blob/main/docs/ANDROID_DOCS.md)
- **AETHER Play TV (`alexon-play-tv`):** [`luxismyname/alexon-play-tv/docs/ANDROID_DOCS.md`](https://github.com/luxismyname/alexon-play-tv/blob/main/docs/ANDROID_DOCS.md)
- **Public Releases Overview:** [`README.md`](../README.md)
