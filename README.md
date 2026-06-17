# Europa Park Trip Guide — Deploy on GitHub Pages

This folder contains a complete installable web app (PWA) for your trip guide. Push it to GitHub and it becomes a real website you can install on your phone like an app — works offline, has its own icon, opens full-screen.

## Files in this folder

- `index.html` — the app itself
- `manifest.json` — tells the phone this is an installable app
- `sw.js` — service worker, enables offline access
- `icon-192.png`, `icon-512.png` — app icons

## Deploy to GitHub Pages (free, ~5 minutes)

1. Go to **github.com**, log in (or create a free account).
1. Click the **+** in the top right → **New repository**.
1. Name it something like `europa-park-guide`. Set it to **Public**. Don’t add a README (we already have one). Click **Create repository**.
1. On the new repo page, click **uploading an existing file** (or drag-and-drop).
1. Upload all 5 files from this folder: `index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`. Commit the changes.
1. Go to the repo’s **Settings** tab → **Pages** (left sidebar).
1. Under “Build and deployment” → Source, choose **Deploy from a branch**. Branch: **main**, folder: **/ (root)**. Click **Save**.
1. Wait about 1 minute. Refresh the page — you’ll see a green box with your live URL, something like:
   `https://yourusername.github.io/europa-park-guide/`

That URL is your live app. Open it on your phone.

## Install on iPhone (Safari)

1. Open your GitHub Pages URL in **Safari** (must be Safari, not Chrome, for this to work on iOS).
1. Tap the **Share** button (square with an arrow up) at the bottom.
1. Scroll down, tap **Add to Home Screen**.
1. Tap **Add**.
1. The app icon appears on your home screen — opens full-screen, no browser bar, works offline.

## Install on Android (Chrome)

1. Open your GitHub Pages URL in Chrome.
1. Tap the **⋮** menu top right.
1. Tap **Add to Home screen** or **Install app**, confirm.

## Updating the app later

If you ever want to change anything: edit the file on GitHub directly (click the file → pencil icon → edit → commit), or re-upload a replacement file. GitHub Pages updates automatically within a minute. Because the service worker always fetches the latest page fresh, your phone will pick up changes the next time you open the app with an internet connection — no need to reinstall.

## Notes

- Checklist progress and language preference (English/Tamil) are saved locally on your device and persist between visits.
- Swipe left or right anywhere in the app to move between tabs.
- Tap **EN / தமிழ்** in the header to switch the entire app’s language instantly.