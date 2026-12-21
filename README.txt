# Little Drops — GitHub Pages PWA

This package uses the latest uploaded `charvi-little-drops-themes (1).html`.

## Publish with GitHub Pages
1. Create a GitHub repository (or open the repository you want to use).
2. Upload **the contents of this folder** to the repository root. `index.html` must be at the root, not inside another folder.
3. Commit the files.
4. In the repository, open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select branch `main` and folder `/(root)`, then Save.
7. Wait for the Pages deployment and open the URL shown in Settings → Pages.

If using a project repository, the URL will usually look like `https://USERNAME.github.io/REPOSITORY/`. The manifest and service-worker paths in this package are relative so they work under that subpath.

## Install on Android
Open the published HTTPS URL in Chrome, allow it to load once, then use Chrome's menu → **Install app** (or **Add to Home screen**).

## Files
- `index.html` — deployment copy with PWA manifest and service-worker registration.
- `manifest.webmanifest` — install metadata.
- `sw.js` — offline app-shell cache.
- `icons/` — rainbow app icon in required sizes.

The original uploaded HTML file is not modified. The PWA wrapper does not intentionally change the app's existing features or stored data. External Google Fonts may need an internet connection.
