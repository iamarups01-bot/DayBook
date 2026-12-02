DAYBOOK — INSTALLABLE PERSONAL TRACKER

WHAT'S INCLUDED
- Daily habit tracking and custom habits
- Mood check-ins and optional mood notes
- Sleep duration logging and sleep goal
- Daily task list and reflection journal
- Monthly calendar, habit matrix and mood calendar
- Insights, streaks and sleep/mood summaries
- JSON backup export/import
- Offline app shell and installable PWA setup

QUICK START (LOCAL PREVIEW)
1. Extract this ZIP.
2. Open a terminal/command prompt in the extracted daybook-app folder.
3. Run: python -m http.server 8000
4. Open http://localhost:8000 in Chrome or Edge.
5. Use the browser's Install button/address-bar install icon.

INSTALL ON ANDROID / SHARE ONLINE
A PWA must be hosted on HTTPS (or localhost) for installation and service-worker offline support.
You can upload the folder contents to GitHub Pages:
1. Create a GitHub repository.
2. Upload index.html, app.js, manifest.webmanifest, sw.js and the icons folder to the repository root.
3. In Settings > Pages, deploy from the main branch and root folder.
4. Open the resulting HTTPS GitHub Pages address in Chrome on Android or Edge/Chrome on desktop.
5. Choose Install app / Add to Home screen.

DATA & PRIVACY
Entries are stored locally in the browser using localStorage. They are not uploaded to a server and do not sync automatically between devices. Export a JSON backup from Settings regularly. Clearing browser/site data may erase entries unless backed up.
