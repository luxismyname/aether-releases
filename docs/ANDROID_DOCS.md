# AETHER Releases (`aether-releases`) — Android Distribution, Static Maven & Trust Docs

> **Current 2027 Flagship Shipped Versions:**  
> `security-v1.1.1` (`:aether-security:1.1.1`) • `studio-v2.2.2` (`:aether-ui:2.2.2`) • `aether-v2.2.2` (AETHER Play TV) • `store-v1.1.2` (AETHER Store) • `drop-v1.1.2` (AETHER Drop)  
> **Repository Role:** Public GitHub Releases binary distribution hub, Gradle Static Maven repository (`maven/`), and dynamic **AETHER Store** catalog (`apps.json`).

---

## 1. Ecosystem 2027 Release & Static Maven Pipeline

```mermaid
flowchart LR
    SEC["aether-security<br/>git tag v1.1.1"] -->|"release.yml"| MAVEN_SEC["aether-releases/maven<br/>com.aether.security:aether-security:1.1.1<br/>+ tag security-v1.1.1"]
    MAVEN_SEC --> STUDIO["aether-unified-studio<br/>git tag v2.2.2"]
    STUDIO -->|"release.yml"| MAVEN_UI["aether-releases/maven<br/>com.aether.studio:aether-ui:2.2.2<br/>(Modifier.Node 120Hz + baseline-prof.txt)<br/>+ tag studio-v2.2.2"]
    MAVEN_SEC --> APPS["Consumer Apps<br/>aether-store v1.1.2<br/>aether-drop v1.1.2<br/>alexon-play-tv v2.2.2"]
    MAVEN_UI --> APPS
    APPS -->|"release.yml + apksigner verify"| HUB["aether-releases Releases<br/>store-v1.1.2 • drop-v1.1.2<br/>aether-v2.2.2 (APK + IPA)"]
    HUB -->|"apps.json + AetherApkVerifier"| STORE["AETHER Store & In-App OTA"]
```

---

## 2. Static Maven Repository Contract (`maven/`)

Because `luxismyname/aether-security` and `luxismyname/aether-unified-studio` are private source repositories, their release workflows publish standard Gradle Maven layouts directly into [`maven/`](../maven/) on this public repository.

```text
maven/
├── com/aether/security/aether-security/
│   ├── maven-metadata.xml (+ .md5/.sha1/.sha256/.sha512)
│   └── 1.1.1/
│       ├── aether-security-1.1.1.aar
│       ├── aether-security-1.1.1.module
│       ├── aether-security-1.1.1.pom
│       └── aether-security-1.1.1-sources.jar
└── com/aether/studio/aether-ui/
    ├── maven-metadata.xml (+ .md5/.sha1/.sha256/.sha512)
    └── 2.2.2/
        ├── aether-ui-2.2.2.aar           # Includes Modifier.Node 120Hz + merged baseline-prof.txt
        ├── aether-ui-2.2.2.module        # Full Gradle Module Metadata
        ├── aether-ui-2.2.2.pom           # Full transitive dependency graph
        └── aether-ui-2.2.2-sources.jar
```

### Dual Resolution Strategy (Composite Build + Static Maven)
All consumer repositories (`aether-unified-studio`, `aether-store`, `aether-drop`, `alexon-play-tv`) configure `settings.gradle.kts` with automatic dual resolution:
1. **Local sibling workspace (`../aether-security`, `../aether-unified-studio`):** Automatically activates Gradle **Composite Build (`includeBuild`)** for instant cross-repo editing and debugging.
2. **Standalone PC or GitHub Actions CI:** Transparently resolves the published AAR, POM, Gradle Module Metadata, and embedded Baseline Profile from `https://raw.githubusercontent.com/luxismyname/aether-releases/main/maven` without requiring any private token or extra repo clones.

### 2027 Shared Toolchain Baseline
- **Gradle:** `9.9.4` (Configuration Cache + Build Cache enabled)
- **AGP / Kotlin / JDK:** AGP `9.5.3` (Built-in Kotlin `2.4.21`), JDK `21`
- **Android SDK:** `compileSdk 37.2`, `targetSdk 37`, `minSdk 24`
- **Compose & Adaptive:** Compose BOM `2026.12.00` (`1.13.1`, Material 3 `1.5.0` Expressive), Adaptive V2 `1.3.0`, Navigation 3, Haze `2.3.0`, ProfileInstaller `1.4.1`

---

## 3. Supply-Chain & In-App OTA Security Contract (`:aether-security:1.1.1`)

All apps (`AETHER Store`, `StudioUpdateManager`, `AppUpdateManager`) delegate APK verification uniformly to `AetherApkVerifier` from `com.aether.security:aether-security:1.1.1`, aligned with official Android App Signing docs (`kb://android/studio/publish/app-signing`):

| Security Control | Requirement |
| :--- | :--- |
| **APK Signature Scheme & CI Assertion** | Release APKs strictly enable **v2 + v3** (`enableV1Signing = false`, `enableV2Signing = true`, `enableV3Signing = true`), and every `release.yml` runs `apksigner verify --print-certs` asserting the exact pinned SHA-256 before uploading to `aether-releases`. |
| **Tag & Asset Filtering** | `aether-v*` (`AETHER-v*.apk`), `studio-v*` (`AetherUnifiedStudio-v*.apk`), `store-v*` (`AetherStore-v*.apk`), `drop-v*` (`AetherDrop-v*.apk`). |
| **HTTPS Origin & Redirect Guard** | Rejects non-HTTPS URLs, pins host allowlist (`github.com`, `objects.githubusercontent.com`, `release-assets.githubusercontent.com`, `github-releases.githubusercontent.com`), validates `/luxismyname/aether-releases/releases/download/` prefix, blocks `..` traversal, and manually validates every redirect hop (max 5 hops, `followRedirects(false)`). |
| **Download Size Cap** | Hard **250 MB** stream cap (`AetherTrustConfig.DEFAULT_MAX_APK_SIZE_BYTES`) to prevent storage exhaustion. |
| **Package & Version Downgrade Guard** | Verifies downloaded archive `packageName` and anti-downgrade `longVersionCode` before launching `FileProvider` / `PackageInstaller` (while preserving explicit historical rollbacks from AETHER Store Version History). |
| **Constant-Time Per-App SHA-256 Pinning** | Extracts signing certificates via `PackageManager.GET_SIGNING_CERTIFICATES` (API 28+) / `GET_SIGNATURES` (API 24–27) and verifies constant-time equality against the per-app `expectedCertSha256` declared in [`apps.json`](../apps.json) (falling back to the top-level manifest default). |
| **Catalog & Maven PR CI** | `.github/workflows/pr-ci.yml` validates `apps.json` schema, checks all local icon/screenshot asset files exist, verifies SHA-256 fingerprint formats, and checks every Static Maven `maven-metadata.xml` and `.sha256` checksum on every PR. |

### Verified Public Signing Certificates (`apps.json`)
- **AETHER Play TV (`com.alexon.aether`):**  
  `74:5D:40:6C:B4:64:DD:2D:C2:09:72:14:13:CC:09:B5:51:AF:EB:3F:43:FE:F2:A8:D0:C1:90:79:E0:69:91:A7`
- **AETHER Unified Studio (`com.aether.studio`):**  
  `6A:70:0A:B1:9E:50:77:CD:3E:85:9B:9C:9A:EA:29:A9:0C:24:45:55:84:5E:8D:1C:21:63:4B:D6:D6:53:A9:84`
- **AETHER Store (`com.aether.store`), AETHER Drop (`com.aether.drop`), and future 2027+ apps:**  
  `C1:8C:A5:93:CD:19:40:70:7C:3D:44:F6:85:68:60:01:66:2F:74:3C:30:A6:89:74:47:5F:CF:97:13:B6:26:E7`

---

## 4. Release Ordering Checklist

Before pushing production tags:
1. **`aether-security` first (if Security SDK changed):**
   - Merge PR to `main`, tag `v<S>`, and verify `security-v<S>` + `maven/com/aether/security/aether-security/<S>/` are live here.
2. **`aether-unified-studio` second (if `:aether-ui` changed):**
   - Merge PR to `main`, tag `v<U>`, and verify `studio-v<U>` + `maven/com/aether/studio/aether-ui/<U>/` are live here.
3. **Consumer apps third (`aether-store`, `aether-drop`, `alexon-play-tv` — can run in parallel):**
   - Ensure `app/build.gradle.kts` pins the published `:aether-ui` and `:aether-security` versions.
   - Ensure `apps.json` carries the matching `expectedCertSha256` for any new app stream.
   - Tag `v<A>` on each repo and verify the signed APK (and iOS IPA for Play TV) publishes cleanly.

---

## 5. Cross-Repository Documentation Map

- **Public Releases Overview:** [`README.md`](../README.md)
- **AETHER Store Catalog Manifest:** [`apps.json`](../apps.json)
- **AETHER Security SDK (`:aether-security`):** [`luxismyname/aether-security/docs/ANDROID_DOCS.md`](https://github.com/luxismyname/aether-security/blob/main/docs/ANDROID_DOCS.md)
- **AETHER Unified Studio (`:aether-ui`):** [`luxismyname/aether-unified-studio/docs/ANDROID_DOCS.md`](https://github.com/luxismyname/aether-unified-studio/blob/main/docs/ANDROID_DOCS.md)
- **AETHER Store:** [`luxismyname/aether-store/docs/ANDROID_DOCS.md`](https://github.com/luxismyname/aether-store/blob/main/docs/ANDROID_DOCS.md)
- **AETHER Drop:** [`luxismyname/aether-drop/docs/ANDROID_DOCS.md`](https://github.com/luxismyname/aether-drop/blob/main/docs/ANDROID_DOCS.md)
- **AETHER Play TV:** [`luxismyname/alexon-play-tv/docs/ANDROID_DOCS.md`](https://github.com/luxismyname/alexon-play-tv/blob/main/docs/ANDROID_DOCS.md)
