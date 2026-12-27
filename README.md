# DEC CT Automator (`ua.dec.ctautomator`)

Android companion app that fuses the **Ukraine DEC MoH Electronic Clinical Trials Register** (`https://clinicaltrials.dec.gov.ua`) with **ClinicalTrials.gov API v2** (`query.locn=Ukraine`) into a local SQLite database (`dec_ukraine_ct.db`), with a compact in-app Chromium browser, built-in Gemini analysis, Developer Mode Debug JSON, and a **Zero-Termux Built-in SSH Reverse Tunnel + Remote Developer/Debugger HTTP Bridge**.

## 1. Download & Install (Signed Release APK)

Download the latest signed APK from [**Releases**](https://github.com/varachnide-ai/dec-ct-automator/releases/latest):

```text
https://github.com/varachnide-ai/dec-ct-automator/releases/download/v1.5.0/DecCtAutomator-v1.5.0-release.apk
```

- **Important:** Uninstall any previous version before installing a new CI release (each GitHub Actions run uses a fresh ephemeral RSA-4096 signing key unless `RELEASE_*` secrets are configured).

## 2. Zero-Termux Built-in Remote Bridge (1 Toggle)

No Termux, no root, and no external accounts are required:

1. Toggle **Built-in Remote Bridge + Auto-Tunnel (No Termux)** ON.
2. The app automatically starts:
   - `BridgeForegroundService` (`dataSync` foreground notification to keep the socket awake when switching apps),
   - `LocalBridgeServer` on `127.0.0.1:8765` with a fresh random 96-bit session token, and
   - `InAppSshTunnel` (embedded `com.github.mwiede:jsch`) opening an outbound SSH reverse tunnel to `nokey@localhost.run` and auto-filling the live `https://<id>.app.lhr.life` URL in the app.
3. Tap **Verify & Copy Live Bridge for Gemini** and paste the copied block into Gemini chat.

*(Termux fallback buttons remain available inside the card if you ever prefer a custom tunnel.)*

## 3. Remote Developer / Debugger HTTP Bridge Endpoints (`127.0.0.1:8765`)

All endpoints require `?token=<SESSION_TOKEN>` or `Authorization: Bearer <SESSION_TOKEN>`:

| Endpoint | Purpose |
| :--- | :--- |
| `GET /health` | Version (`1.5.0`), status, fusion counts, and endpoint list |
| `GET /fused?q=&limit=50` | Search `v_fused_ukraine_trials` (NCT ID, Study ID, DEC protocol) |
| `GET /sql?q=SELECT+...` | Single read-only `SELECT` / `WITH` / `PRAGMA` / `EXPLAIN` query (max 500 rows) |
| `GET /debug` | Full Developer Debug JSON + built-in tunnel URL + live log tail |
| `GET /logs?tail=8000` | Current UI status + live log buffer tail |
| `GET /exports` | List exported JSON files in app storage |
| `GET /exports/get?file=<name>` | Pull full JSON content of an exported file |
| `GET /dec/fetch?path=/` | Direct HTTPS proxy fetch of `clinicaltrials.dec.gov.ua` |
| `GET /run/self_test` | Run on-device self-test suite (SQLite view, exports dir, live CT.gov + DEC probe) |
| `GET /run/probe` | Remotely trigger live CT.gov + DEC HTTPS connectivity probe |
| `GET /run/dec?code=<CODE>&prof=<ID>&mode=search` | Remotely drive in-app Chromium WebView + Livewire 3 and return captured JSON |
| `GET /run/fuse?limit=5` | Remotely fuse `1..25` unmatched CT.gov Ukraine Study IDs against DEC |
| `GET /run/ctgov_sync` | Remotely trigger full ClinicalTrials.gov API v2 Ukraine sync |

## 4. Security Model
- Loopback-only (`127.0.0.1:8765`), fresh 96-bit random token per session.
- `/sql` strictly enforces single read-only queries (`SELECT`/`WITH`/`PRAGMA`/`EXPLAIN`, no semicolons).
- `/exports/get` strictly validates basenames (no path traversal).
- SSL override (`primaryError=3`) and `/dec/fetch` are strictly scoped to `clinicaltrials.dec.gov.ua`.
- Toggle **Built-in Remote Bridge + Auto-Tunnel** OFF when finished to immediately close both the SSH tunnel and loopback server.
