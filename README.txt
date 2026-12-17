MY LITTLE LIFE PLANNER — ANDROID PWA
====================================

FILES
- index.html: upgraded application (keeps the original 12 planner sections)
- manifest.webmanifest: install metadata and app icons
- sw.js: offline cache / service worker
- icon-192.png, icon-512.png, icon.svg: app icons

RUN LOCALLY
A service worker and PWA installation require HTTPS or localhost. Do not open index.html directly from the Android Files app if you want offline/PWA features.

DEPLOY (FREE STATIC HOSTING)
Option A — GitHub Pages
1. Create a free GitHub repository.
2. Upload every file in this folder to the repository root.
3. Open Settings → Pages.
4. Select Deploy from a branch, choose main and /(root), then Save.
5. Wait for the HTTPS site URL to appear.

Option B — Netlify Drop
1. Open https://app.netlify.com/drop in Chrome.
2. Upload this entire folder (or its ZIP after extracting it).
3. Netlify publishes an HTTPS URL.

INSTALL ON ANDROID
1. Open the deployed HTTPS URL in Chrome.
2. Open the ⋮ menu and choose Install app / Add to Home screen.
3. Launch it from the new home-screen icon.

DATA & PRIVACY
- Existing v1 data in localStorage is migrated into IndexedDB on first load.
- Data remains local to this browser/device. It is not cloud-synced.
- Use Settings → Download full backup (JSON) regularly.
- Restore replaces the current planner data after confirmation.
- The Personal Assistant is a local, rule-based helper; it does not call an AI service or send private data anywhere.
- Notifications require permission and the app/browser to be active. Web push/background reminders are not included; browsers do not guarantee exact-time notifications from a closed static PWA.
- Offline caching works after the first successful visit over HTTPS. Updates are picked up by the service worker lifecycle.

VALIDATION NOTES
- JavaScript syntax checked with Node.js.
- A full headless browser interaction run was blocked by the execution environment's browser/network policy, so test the deployed build on your Android Chrome device before relying on reminders or offline behavior.
