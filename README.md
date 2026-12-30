# Easy PDF

A lightweight, installable Progressive Web App (PWA) for viewing, verifying digital signatures, sharing, and printing PDF documents directly in the browser on GitHub Pages.

## Features
- **View:** Multi-page PDF rendering with zoom controls and offline local storage (`IndexedDB`).
- **Verify (Blue Tick):** Inspects embedded cryptographic digital signatures (`/Sig` / `/ByteRange`), signer metadata, timestamp, and SHA-256 byte integrity.
- **Open With:** Launches the PDF in a new browser tab to trigger the system external app chooser.
- **Share:** Shares the PDF file directly via the native OS share sheet (`Web Share API`).
- **Print & Delete:** Direct print formatting and local library cleanup.

## GitHub Pages Deployment
1. Upload `index.html`, `manifest.json`, `sw.js`, `icon.svg`, and `.nojekyll` to the root of your GitHub repository.
2. Open **Settings → Pages → Build and deployment → Source**.
3. Select **Deploy from a branch**, choose `main` (`/root`), and click **Save**.
4. Open `https://<your-username>.github.io/<repo-name>/` in Chrome and tap **Install Easy PDF App** (or **Add to Home Screen**).
