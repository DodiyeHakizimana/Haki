HAKI ENTERPRISE – INSTALLABLE PWA

FILES
- index.html: your existing personal finance app, with PWA setup added
- manifest.json: app name, icon, and installation settings
- service-worker.js: caches the app for offline use
- icon-192.png and icon-512.png: app icons

HOW TO INSTALL ON ANDROID
1. Publish ALL files in this folder to the same folder on an HTTPS host.
   GitHub Pages is a free option.
2. Open the published HTTPS address in Chrome on Android.
3. Wait for the page to load once while online.
4. Open Chrome's menu (three dots) and choose "Install app" or
   "Add to Home screen", then confirm.
5. Open HAKI from its new home-screen icon. After its first successful
   online load, the cached app shell can open offline.

GITHUB PAGES QUICK STEPS
1. Sign in to github.com and create a new public repository, e.g. haki-enterprise.
2. Upload the five files in this folder to the repository's root.
3. In the repository, open Settings > Pages.
4. Under Build and deployment, choose "Deploy from a branch".
5. Select branch "main" and folder "/ (root)", then Save.
6. Wait for GitHub Pages to publish. Open the HTTPS URL it provides.

DATA NOTE
Your finance records are stored in the browser's local storage on that device.
Installing this hosted version is a separate browser origin from opening the old
local HTML file, so records from the old file do not automatically transfer.
Use the old app's Backup Data feature and then Restore Data in the installed
version to transfer your records. Keep regular JSON backups.
