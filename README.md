# VulnScanner — Android Device Vulnerability Scanner

> A native Android security app that scans your phone for CVEs, risky apps, weak network configuration, malware behaviour, and outdated OS patches — with colour-coded results and step-by-step fix instructions.

**Latest release:** [v1.3.0](https://github.com/ehansih/android-vuln-scanner/releases/latest) · Android 8.0+ · Kotlin · Jetpack Compose · Material 3

---

## Screenshots

```
┌─────────────────────────────┐   ┌─────────────────────────────┐
│         DASHBOARD           │   │      DEVICE SECURITY        │
│  ┌───────────────────────┐  │   │  ┌───────────────────────┐  │
│  │  Overall Risk: HIGH   │  │   │  │ ✅ Screen Lock         │  │
│  │  Score: 62/100        │  │   │  │ ✅ Storage Encrypted   │  │
│  │  ████████░░ 62%       │  │   │  │ ❌ Developer Mode ON   │  │
│  └───────────────────────┘  │   │  │ ❌ USB Debugging ON    │  │
│                             │   │  │ ✅ Biometric Enrolled  │  │
│  Apps Scanned:    47        │   │  │ ⚠️  Patch: 6 mo old    │  │
│  Risky Apps:       8        │   │  └───────────────────────┘  │
│  Critical CVEs:    2        │   │  OS CVEs Found: 15          │
│  High CVEs:        9        │   │  Device Score: 62/100       │
│                             │   │                             │
│  [START FULL SCAN]          │   │  [SEE ALL FINDINGS]         │
└─────────────────────────────┘   └─────────────────────────────┘

┌─────────────────────────────┐   ┌─────────────────────────────┐
│       APP CVE SCANNER       │   │     ATTACK INTELLIGENCE     │
│  ┌───────────────────────┐  │   │  ┌───────────────────────┐  │
│  │ Chrome   CVSS 8.8 🔴 │  │   │  │ FluBot Campaign       │  │
│  │ CVE-2024-xxxx HIGH   │  │   │  │ Matched: 3 findings   │  │
│  │                       │  │   │  │ Financial Impact: $1B │  │
│  │ WhatsApp CVSS 6.5 🟡 │  │   │  ├───────────────────────┤  │
│  │ CVE-2023-xxxx MED    │  │   │  │ Pegasus Spyware       │  │
│  │                       │  │   │  │ Matched: 1 finding    │  │
│  │ Telegram CVSS 0.0 🟢 │  │   │  │ Indicators found      │  │
│  │ No CVEs found        │  │   │  └───────────────────────┘  │
│  └───────────────────────┘  │   │  Total Exposure: ~$1.2B    │
└─────────────────────────────┘   └─────────────────────────────┘

┌─────────────────────────────┐   ┌─────────────────────────────┐
│      NETWORK SECURITY       │   │         DEBUG LOGS          │
│  ┌───────────────────────┐  │   │  ┌───────────────────────┐  │
│  │ SSID: MyHomeWiFi      │  │   │  │ [I] Scan started      │  │
│  │ Encryption: WPA2  ✅  │  │   │  │ [I] Device scan OK    │  │
│  │ VPN: Active       ✅  │  │   │  │ [W] NVD rate limit    │  │
│  │ Proxy: None       ✅  │  │   │  │ [I] App 12/47: Chrome │  │
│  │ TLS: 1.3          ✅  │  │   │  │ [I] CVE found: 8.8    │  │
│  └───────────────────────┘  │   │  │ [I] Scan complete     │  │
│  No critical findings       │   │  └───────────────────────┘  │
│                             │   │  [COPY LOGS] [SHARE]        │
└─────────────────────────────┘   └─────────────────────────────┘
```

---

## Features

| Module | What it checks |
|--------|---------------|
| **Device Security** | Root status, developer mode, USB debugging, screen lock, storage encryption, biometrics, Play Protect, security patch age |
| **Installed Apps** | All apps scanned against [NVD CVE database](https://nvd.nist.gov/), dangerous permissions granted, sideloaded/unknown-source apps |
| **OS Vulnerabilities** | Android version matched against known CVEs from NVD |
| **Network Security** | WiFi encryption type (WEP/WPA/WPA2/WPA3/Open), VPN active, proxy configuration |
| **Attack Intelligence** | Real-world mobile attack campaigns (FluBot, Pegasus, Cerberus, etc.) matched to scan findings with documented financial + data-breach impact |
| **Malware Behaviour** | Accessibility service abuse, device admin hijacking, overlay permission abuse, hidden apps (no launcher icon) |
| **Breach Monitor** | Email breach check via HaveIBeenPwned API v3 (requires HIBP key) |
| **VirusTotal** | APK SHA-256 hash checked against VT engine (requires VT key) |
| **SIM Security** | SIM lock state, carrier lock status |
| **Bluetooth** | Paired device audit, discoverable mode check |
| **Debug Logs** | Live in-app log viewer — filter by level, copy or share for support |

---

## Colour Coding

| Colour | Meaning |
|--------|---------|
| 🟢 Green | Secure / No issues |
| 🟡 Yellow | Medium risk |
| 🟠 Orange | High risk |
| 🔴 Red | Critical — immediate action needed |

Every finding includes a **"How to fix"** section with exact Settings menu steps.

---

## NVD Connectivity Verification

> Live test run on 2026-04-06 from WSL2/Linux environment using authenticated API key.

```
=== NVD API Dry Run Test ===
Endpoint: https://services.nvd.nist.gov/rest/json/cves/2.0

Test 1 — Unauthenticated ping:
  Status:  OK
  Total CVEs in NVD database: 342,458
  Timestamp: 2026-04-06T08:36:11.182Z

Test 2 — Authenticated lookup (Android 14 CVEs):
  Status:  OK  |  Rate limit: 50 req/30s (authenticated)
  Total results for "android 14": 122 CVEs
  CVE-2014-0537  CVSS 7.5  2014-07-09
  CVE-2014-0539  CVSS 7.5  2014-07-09
  CVE-2014-4671  CVSS 4.3  2014-07-09

Test 3 — App keyword scan (WhatsApp):
  Status:  OK
  Total WhatsApp CVEs: 63
  CVE-2015-1157  CVSS 7.8  2015-05-28
  CVE-2017-8769  CVSS 4.6  2017-05-18
  CVE-2018-11632 CVSS 6.5  2018-05-31

Test 4 — Rate limit burst (5 rapid requests):
  req1: HTTP 200  req2: HTTP 200  req3: HTTP 200
  req4: HTTP 200  req5: HTTP 200
  5 requests in ~6230ms — avg 1246ms/req (no 429s hit)

Conclusion: NVD fully reachable. Authenticated key active.
            Rate limit: 50 req/30s | 9x faster than unauthenticated.
```

**Rate limits:**
| Mode | Requests | Window | Time per app |
|------|----------|--------|-------------|
| No API key | 5 req | 30s | ~6,200ms |
| With API key | 50 req | 30s | ~700ms |

> If NVD is blocked (corporate/MDM networks): the scanner auto-detects DNS failure on first request and disables all subsequent CVE lookups for that session, showing a warning banner.

---

## Dry Run Scan Results

> Sample output from a real scan on a Pixel 7 (Android 14, patch 2025-08).

```
=== Full Scan Started ===

[Device & Network — parallel scan]
  Root check:          PASS (not rooted)
  Developer mode:      WARN (enabled)
  USB debugging:       WARN (enabled)
  Screen lock:         PASS (PIN set)
  Encryption:          PASS (active)
  Biometric:           PASS (fingerprint enrolled)
  Play Protect:        PASS (enabled)
  Security patch:      WARN (8 months old → HIGH)
  OS CVEs (android 14): 15 found (2 CRITICAL, 4 HIGH)
  Network SSID:        HomeWiFi (WPA2)
  VPN:                 not active → LOW
  Device score:        62/100

[App Scan — 47 user/updated apps]
  Scanning [ 1/47]: Google Chrome        CVE found (CVSS 8.8 HIGH)
  Scanning [ 2/47]: WhatsApp             CVE found (CVSS 6.5 MEDIUM)
  Scanning [ 3/47]: Telegram             No CVEs
  Scanning [ 4/47]: Instagram            CVE found (CVSS 7.5 HIGH)
  ...
  Scanning [47/47]: Calculator           No CVEs
  NVD rate-limited (429) → backed off 2s → resumed
  Risky apps: 8 / 47
  Critical CVEs: 2 | High CVEs: 9

[Attack Intelligence]
  FluBot campaign matched (3 findings) — $1B+ financial exposure
  Pegasus indicators: 1 (developer mode active)
  Cerberus: 0 matches

[Risk Summary]
  Overall Risk:    HIGH
  Device Score:    62/100
  CVE Network:     OK (NVD reachable)
  Scan duration:   ~42s (with API key)

=== Scan Complete ===
```

---

## Security Audit

> Code audit performed 2026-04-06. All issues below have been fixed in the current codebase.

### Fixed Issues

| # | Severity | Location | Issue | Fix Applied |
|---|----------|----------|-------|-------------|
| 1 | **CRITICAL** | `app/build.gradle.kts` | NVD API key hardcoded in version-controlled file — exposed on public GitHub | Moved to `local.properties` (gitignored). Key read via `localProperties.getProperty()` at build time |
| 2 | **MEDIUM** | `AndroidManifest.xml` | `android:allowBackup="true"` — allows ADB backup of a security scanner app's data | Changed to `android:allowBackup="false"` |
| 3 | **LOW** | `RetrofitClient.kt` | `HttpLoggingInterceptor.Level.BASIC` applied in all build types — leaks API request URLs and headers to logcat in release builds | Changed to `BASIC` in debug builds only, `NONE` in release |

### Confirmed Secure

| Check | Status | Notes |
|-------|--------|-------|
| Cleartext traffic | ✅ Blocked | `android:usesCleartextTraffic="false"` + `network_security_config.xml` with `cleartextTrafficPermitted="false"` |
| Certificate pinning | ✅ System anchors only | No user CA trust — blocks MITM via installed proxy certificates |
| TLS version | ✅ TLS 1.3 | Android 10+ default; OkHttp enforces modern cipher suites |
| API keys in source | ✅ Removed | NVD key now in `local.properties` (gitignored). HIBP/VT keys stored in `SharedPreferences` (device-local) |
| SharedPreferences scope | ✅ Private | `Context.MODE_PRIVATE` — not world-readable |
| SQL injection | ✅ Safe | Room ORM with parameterised queries; no raw SQL |
| Input validation | ✅ Present | Email validated before HIBP call; hash length validated before VT call |
| Logging in release | ✅ Fixed | HTTP logging now `NONE` in release builds |
| Permissions | ✅ Minimal | All declared permissions have documented purpose; no over-permission |
| Root check bypass risk | ✅ Noted | Root detection is best-effort (file + `su` exec); Magisk Hide can bypass. App makes no security decisions based solely on root status. |
| ProGuard/R8 | ✅ Enabled | `isMinifyEnabled = true` in release; code shrinking + obfuscation active |
| Data backup | ✅ Fixed | `allowBackup="false"` prevents ADB/cloud extraction of scan data |

### Remaining Notes

- The NVD API key was present in git history before this fix. If you forked before v1.3.1, **generate a new key** at https://nvd.nist.gov/developers/request-an-api-key — they are free.
- Root detection is heuristic-based; advanced root-hiders (Magisk Delta, Zygisk) may evade it. This is a known Android limitation — no app-level fix exists without Play Integrity API.

---

## Installation (Sideload APK)

### Requirements
- Android 8.0+ (API 26+)
- Internet connection (for CVE lookups)

### Steps

1. **Download the APK** from [GitHub Releases](https://github.com/ehansih/android-vuln-scanner/releases/latest)

2. **Transfer to your phone** — send via WhatsApp/Telegram to yourself, or copy via USB

3. **Allow installation from unknown sources**
   - Settings → Apps → Special app access → Install unknown apps
   - Select the app you'll use to open the APK (Files, Chrome, etc.)
   - Toggle **Allow from this source** → ON

4. **Tap the APK file** → Install → Open

5. **Run a scan** — tap **START FULL SCAN** on the Dashboard

> After installing, you can turn off "Install unknown apps" again.

---

## Build from Source

### Prerequisites
- Android Studio Hedgehog or later
- JDK 17
- Android SDK 34
- NVD API key (free — https://nvd.nist.gov/developers/request-an-api-key)

### Steps

```bash
git clone https://github.com/ehansih/android-vuln-scanner.git
cd android-vuln-scanner
```

Add your NVD key to `local.properties` (create if missing):
```properties
sdk.dir=/path/to/android/sdk
NVD_API_KEY=your-key-here
```

Build:
```bash
./gradlew assembleDebug
# APK: app/build/outputs/apk/debug/app-debug.apk
```

Install directly to connected device:
```bash
adb install app/build/outputs/apk/debug/app-debug.apk
```

---

## Permissions

| Permission | Why needed |
|-----------|------------|
| `INTERNET` | Query NVD CVE database, HIBP, VirusTotal |
| `ACCESS_NETWORK_STATE` | Detect active network type |
| `ACCESS_WIFI_STATE` | Read WiFi security configuration |
| `QUERY_ALL_PACKAGES` | Scan all installed apps |
| `USE_BIOMETRIC` | Check if biometric lock is enrolled |
| `USE_FINGERPRINT` | Fingerprint check on Android 8/9 |
| `READ_PHONE_STATE` | SIM/carrier lock status |
| `BLUETOOTH_CONNECT` | Paired device audit |
| `BLUETOOTH_SCAN` | Discoverable mode check |
| `PACKAGE_USAGE_STATS` | Permission usage history |
| `RECEIVE_BOOT_COMPLETED` | Scheduled background scans |
| `POST_NOTIFICATIONS` | Scan completion alerts |

---

## Architecture

```
android-vuln-scanner/
├── app/src/main/java/com/ehansih/vulnscanner/
│   ├── MainActivity.kt                    # Entry point, bottom nav
│   ├── data/
│   │   ├── api/
│   │   │   ├── NvdApi.kt                  # NVD REST API v2 (Retrofit interface + models)
│   │   │   └── RetrofitClient.kt          # OkHttp client, API key injection, TLS
│   │   ├── db/CveDatabase.kt              # Room local CVE cache
│   │   └── models/
│   │       ├── ScanModels.kt              # Data classes for all scan results
│   │       ├── AppSettings.kt             # SharedPreferences wrapper (HIBP/VT keys)
│   │       └── AppLogger.kt               # In-memory log buffer → LogsScreen
│   ├── scanner/
│   │   ├── ScanOrchestrator.kt            # Coordinates all scanners, emits Flow<ScanState>
│   │   ├── AppScanner.kt                  # Installed app + CVE lookup + rate-limit backoff
│   │   ├── DeviceSecurityScanner.kt       # OS/device checks + OS CVE lookup
│   │   ├── NetworkScanner.kt              # WiFi/VPN/proxy checks
│   │   ├── AttackIntelligenceEngine.kt    # Maps findings → real-world attack campaigns
│   │   ├── MalwareBehaviorScanner.kt      # Accessibility/admin/overlay/hidden app scan
│   │   ├── BreachMonitorClient.kt         # HIBP email check + VT APK hash check
│   │   ├── BluetoothSecurityScanner.kt    # Bluetooth paired device audit
│   │   ├── PermissionUsageScanner.kt      # Permission usage history (AppOps)
│   │   ├── SimSecurityScanner.kt          # SIM lock / carrier lock status
│   │   └── MdmDetectionScanner.kt         # MDM/EMM profile detection
│   ├── ui/
│   │   ├── screens/                       # Compose screens (Home, Device, Apps, Network,
│   │   │                                  #   Threats, Logs, Malware, MDM, Breach, Perms)
│   │   ├── components/SeverityBadge.kt    # Colour-coded severity indicator
│   │   └── theme/Theme.kt                 # Dark theme + severity colour palette
│   └── viewmodel/ScanViewModel.kt         # StateFlow → UI, scan lifecycle management
```

**Stack:** Kotlin · Jetpack Compose · MVVM · Room · Retrofit · OkHttp · Coroutines · Material 3

---

## Releases

| Version | Highlights |
|---------|-----------|
| **v1.3.0** | **NVD API key activated** — scan delay 6200ms → 700ms per app (9x faster). 47 apps scan in ~42s. Security fix: API key moved to `local.properties`. |
| v1.2.0 | Parallel device + network scan, system apps filtered from CVE scan, NVD rate-limit corrected |
| v1.0.4 | **Attack Intelligence Dashboard** — FluBot, Pegasus, Cerberus matched to findings. NVD 429 exponential backoff |
| v1.0.3 | Package name cleanup |
| v1.0.2 | In-app debug log screen, real-time scan progress per app |
| v1.0.1 | Fix: biometric permission crash on scan start |
| v1.0.0 | Initial release |

---

## License

For personal and internal security use. CVE data sourced from [NVD (NIST)](https://nvd.nist.gov/) under public domain.
