# Money Tracker Web App

This is a small standalone web app / PWA.

## Files
- `index.html` — main app
- `manifest.webmanifest` — app install metadata
- `sw.js` — offline cache/service worker
- `icon-192.png` and `icon-512.png` — app icons

## Important
For iPhone Home Screen use, this needs to be hosted online over HTTPS.

The easiest deployment options:
1. Netlify Drop:
   - Go to Netlify Drop
   - Drag this folder or the ZIP contents onto the page
   - Open the generated URL on iPhone Safari
   - Tap Share → Add to Home Screen

2. GitHub Pages:
   - Create a repository
   - Upload these files
   - Enable GitHub Pages
   - Open the Pages URL on iPhone Safari
   - Tap Share → Add to Home Screen

Data saves privately on the device using browser localStorage.
