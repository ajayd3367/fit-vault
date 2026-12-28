# Fit Vault 2.0

A mobile-first personal fitness tracker built as a static web app.

## Run locally
Open `index.html` in a modern browser. For PWA/service-worker testing, use a local static server (service workers do not work from `file://`).

## Publish on GitHub Pages
1. Create a GitHub repository.
2. Upload `index.html`, `manifest.webmanifest`, `sw.js`, and `icon.svg` to the repository root.
3. Open **Settings → Pages**.
4. Select the branch and `/ (root)` folder, then save.
5. Open the published HTTPS URL on your phone.
6. In Safari on iPhone, use **Share → Add to Home Screen**.

## Data and backups
- App data is stored in browser LocalStorage on that device/browser.
- Use **More → Export full backup** regularly.
- Restoring a backup replaces current app data after creating a pre-restore safety copy in LocalStorage.
- Clearing browser/site data can erase app records.
- A best-effort migration reads the legacy `fitvault_2027_state_v1` key if the new v2 key does not exist.

## First version scope
Dashboard, 7-day workout cycle, stable exercise IDs, set drafts, rest timer, check-ins, simple calorie/protein log, progress chart, JSON backup/restore, CSV check-in export, PWA shell caching.

## Known limitations for this first build
- Nutrition is intentionally simple: calories and protein only.
- No cloud sync or multi-device sync.
- Service-worker installation and iOS home-screen behavior should be verified after publishing over HTTPS.
- The workout cycle advances after a completed workout; use the day selector to choose another day.


### App icons (iPhone and PWA)
The package includes `apple-touch-icon.png` (180×180), `icon-192.png`, and `icon-512.png`. Keep these files in the repository root alongside `index.html` and `manifest.webmanifest`. After deploying an icon update, remove the old Home Screen shortcut and add it again from Safari because iOS caches installed web app icons.
