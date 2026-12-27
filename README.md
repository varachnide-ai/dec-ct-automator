# DEC CT Automator (`ua.dec.ctautomator`)

Android companion app that fuses the **Ukraine DEC MoH Electronic Clinical Trials Register** (`https://clinicaltrials.dec.gov.ua`) with **ClinicalTrials.gov API v2** (`query.locn=Ukraine`) into a local SQLite database (`dec_ukraine_ct.db`), with a compact in-app Chromium browser, built-in Gemini analysis, Developer Mode Debug JSON, and a guided **Termux + Cloudflare Tunnel** HTTP bridge.

## 1. Download & Install (Signed Release APK)

Download the latest signed APK from [**Releases**](https://github.com/varachnide-ai/dec-ct-automator/releases/latest):

```text
https://github.com/varachnide-ai/dec-ct-automator/releases/download/v1.4.0/DecCtAutomator-v1.4.0-release.apk
```

- **Important:** Uninstall any previous version before installing a new CI release (unless `RELEASE_*` signing secrets are configured in repository settings, each GitHub Actions build signs with a fresh ephemeral RSA-4096 keystore).
- **Android install:** Tap the downloaded `.apk` and allow installation from your browser/file manager.
- **Termux install:**
  ```bash
  curl -L -o ~/storage/downloads/DecCtAutomator.apk \
    https://github.com/varachnide-ai/dec-ct-automator/releases/download/v1.4.0/DecCtAutomator-v1.4.0-release.apk
  termux-open ~/storage/downloads/DecCtAutomator.apk
  ```

## 2. Core Workflow Inside the App

1. **Small In-App Browser (`240dp`):** Visible by default at the top of the app (toggleable via **Hide / Show App Browser**). Includes a host-scoped TLS/SSL override strictly for `clinicaltrials.dec.gov.ua` to bypass Android `SSL_UNTRUSTED` (`primaryError=3`).
2. **Sync ClinicalTrials.gov Ukraine Scope:** Tap **Sync CT.gov API** to pull all Ukraine studies (`OrgStudyId`, `SecondaryId`, sites, sponsors, phases, dates) into SQLite (`ctgov_ukraine_studies` & `ctgov_ukraine_sites`).
3. **Fuse DEC Register by Study Identifier:** Tap **Fuse DEC via CT.gov Study IDs (Ukraine Scope)** to query `clinicaltrials.dec.gov.ua` Livewire 3 (`#f-code`) using unmatched `OrgStudyId` codes and join both sources in SQL view `v_fused_ukraine_trials`.
4. **Developer Mode (Debug JSON):** Toggle **Developer Mode (Debug JSON)** at the bottom to inspect, copy, or export SQLite table counts, fusion stats, live endpoint probes, and last DEC run diagnostics.
5. **In-App Gemini Analysis:** Enter your Gemini API key (stored locally in `SharedPreferences` on device only) and tap **Analyze w/ Gemini** (`gemini-2.5-flash`).

## 3. Guided Termux Connector (Expose Browser, SQL & Debug Log to Gemini)

Because `clinicaltrials.dec.gov.ua` can block or reset connections from cloud IPs outside Ukraine, the app includes a loopback-only (`127.0.0.1:8765`) token-authenticated HTTP JSON bridge with a **3-step guided Termux connector** built into the UI:

1. **Step 1 — Copy Termux Command:** Toggle **Local HTTP Bridge** ON (or tap **1. Copy Termux Cmd**, which auto-starts the bridge and copies an idempotent one-liner containing your random per-session token).
2. **Step 2 — Launch Termux & Paste:** Tap **2. Open Termux** (if Termux isn't installed, the button opens the [F-Droid Termux page](https://f-droid.org/packages/com.termux/)). Paste the copied command and press **Enter**:
   ```bash
   command -v cloudflared >/dev/null 2>&1 || pkg install -y cloudflared && \
     echo "=== DEC BRIDGE TOKEN: <SESSION_TOKEN> ===" && \
     curl -s "http://127.0.0.1:8765/health?token=<SESSION_TOKEN>" && echo "" && \
     cloudflared tunnel --url http://127.0.0.1:8765
   ```
3. **Step 3 — Verify & Copy for Gemini:** Copy the `https://<random>.trycloudflare.com` URL printed by Termux, paste it into box **3** in the app, and tap **3. Verify Tunnel & Copy Bridge for Gemini**. The app verifies `HTTP 200` on `/health` end-to-end and copies a ready-to-paste block with all endpoints.

### Local HTTP Bridge Endpoints (`127.0.0.1:8765`)

All endpoints require `?token=<SESSION_TOKEN>` or `Authorization: Bearer <SESSION_TOKEN>`:

| Endpoint | Description |
| :--- | :--- |
| `GET /health` | App version, status, and `v_fused_ukraine_trials` fusion summary |
| `GET /fused?q=<TERM>&limit=50` | Search fused Ukraine trials (NCT ID, Study ID, sponsor, title, DEC protocol code) |
| `GET /sql?q=SELECT+...` | Execute a single read-only `SELECT` / `WITH` / `PRAGMA` / `EXPLAIN` query (max 500 rows) |
| `GET /dec/fetch?path=/` | Fetch any path on `https://clinicaltrials.dec.gov.ua` through the device's local network |
| `GET /debug` | Full Developer Debug JSON + recent live log lines |

### Security Model
- Bridge binds strictly to `127.0.0.1` (never `0.0.0.0`).
- Random 96-bit session token generated fresh every time the bridge starts.
- `/sql` rejects write/DDL statements and multi-statement queries (`;`).
- `/dec/fetch` and WebView SSL bypass are strictly restricted to `clinicaltrials.dec.gov.ua`.
- Turn off the **Local HTTP Bridge** switch and stop `cloudflared` (`Ctrl+C`) in Termux when finished.

## 4. Building via GitHub Actions

Push an updated `project_archive.b64.txt` to `main` to automatically trigger `.github/workflows/build-apk.yml`, which decodes the source, compiles R8-minified `assembleRelease` + `bundleRelease`, verifies signatures with `apksigner verify`, generates SHA-256 checksums, and publishes the GitHub Release.
