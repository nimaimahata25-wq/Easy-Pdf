# Easy PDF (Deployment Ready — WebAPK + Android Open With)

A lightweight, installable Progressive Web App (PWA) for viewing, verifying digital signatures (with Blue Tick seal), sharing, and printing PDF documents on GitHub Pages.

## Included Files
- `index.html` — Core PDF viewer, digital signature inspector, and `window.launchQueue` file handler.
- `manifest.json` — PWA manifest with `file_handlers` (`application/pdf`, `.pdf`) and PNG icons for Android WebAPK registration.
- `sw.js` — Service worker for offline app-shell caching.
- `icon-192.png` & `icon-512.png` — Required PNG icons so Android Chrome builds a full WebAPK.
- `icon.svg` — Scalable vector icon.
- `.nojekyll` — Ensures GitHub Pages serves all files directly without Jekyll processing.

## GitHub Pages Deployment
1. Upload all files in this folder to the root of your GitHub repository.
2. Go to **Settings → Pages → Build and deployment → Source**, select **Deploy from a branch**, pick `main` (`/root`), and click **Save**.
3. Open `https://<your-username>.github.io/<repo-name>/` in **Google Chrome** on Android.
4. Uninstall any previous shortcut first, then tap **⋮ → Install app** (or **Install Easy PDF App**) so Android registers **Easy PDF** in the system **Open with** menu.
