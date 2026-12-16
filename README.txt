PR WORKOUT — iPHONE PWA PACKAGE

This is an installable Progressive Web App. It must be hosted on an HTTPS website for the iPhone's Add to Home Screen installation flow and service-worker offline support to work.

FILES
- index.html: the workout app
- manifest.webmanifest: app name, launch behavior, and icons
- sw.js: offline app-shell cache
- icon-192.png / icon-512.png: app icons

PUBLISH
1. Upload the CONTENTS of this folder to a static HTTPS host (for example, a static-site host such as Netlify or GitHub Pages).
2. Open the resulting HTTPS site in Safari on the iPhone.
3. Tap Share, then Add to Home Screen, then Add.
4. Launch PR Workout from the new Home Screen icon.

IMPORTANT DATA MIGRATION
Before switching, open the existing PR Workout app in the same browser where your saved workouts currently live. Go to All Exercises & PRs > Export backup. Save the JSON backup somewhere accessible on your iPhone.
Then open the newly hosted PWA, go to All Exercises & PRs > Import backup, and select that JSON file. This brings over your custom exercises, workout history, and PR history.

STORAGE
The PWA stores the app database in IndexedDB and also maintains a localStorage fallback. The service worker caches the app shell for offline launches after the first successful online visit. Data is local to that browser installation/device; export backups periodically. This package does not provide cloud sync between devices.
