# SKS Jump Rope Tracker

A mobile-first, English-language jump rope workout tracker and installable PWA.

## Features
- Start, pause, resume and finish workout timer
- Accurate elapsed time using the browser's monotonic clock (`performance.now()`)
- Hours:Minutes:Seconds timer display
- Log jumps, duration, sets, body weight, intensity and notes
- Dashboard statistics and progress chart
- Workout history, edit/delete and CSV export
- Local browser storage
- PWA manifest, portrait orientation and offline service worker

## Publish with GitHub Pages
1. Create a new GitHub repository, for example `sks-jump-rope`.
2. Upload **all files and folders** from this project. Keep `index.html` in the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch **main** and folder **/(root)**, then Save.
6. Wait for GitHub Pages to publish. Your site URL will look like:
   `https://YOUR-USERNAME.github.io/sks-jump-rope/`

## Install on Android
1. Open the published HTTPS link in Chrome on your phone.
2. Open Chrome's three-dot menu.
3. Tap **Install app** or **Add to Home screen**.
4. Confirm. The app will appear on your home screen.

## Notes
- Workout records are stored in the browser's local storage on that device. CSV export is available for backups.
- GitHub Pages serves the app; it does not synchronize workout data between devices.
- The timer measures elapsed time independently of screen refresh frequency. The display refreshes while the page is active and catches up when the browser becomes active again.
