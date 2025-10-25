# My Beauty App (Face Shape + Personalized Makeup)

A private, on-device PWA that scans your face shape (MediaPipe FaceMesh) and gives makeup tips customized to your profile (undertone, eye color, hair color, finish preferences).

## Quick Start
1. Open `index.html` directly, or host it (GitHub Pages instructions below).
2. Click **Start Camera** or **Upload Photo** to analyze face shape.
3. Fill **Your Profile** and **Save a Look**.

## GitHub Pages Hosting
1. Create a new public repo on GitHub (e.g., `my-beauty-app`).
2. Upload all files from this folder to the repo root (drag & drop in the web UI).
3. Ensure `.nojekyll` exists at the repo root.
4. In **Settings → Pages**, set:
   - **Source**: `Deploy from a branch`
   - **Branch**: `main` and `/ (root)`
   - Click **Save**.
5. Your site will publish at `https://<username>.github.io/<repo>/`.

## Local Dev (optional)
```bash
# using a simple http server for local testing
python3 -m http.server 5500
# then open http://localhost:5500 in your browser
```

## Files
- `index.html` – app shell
- `style.css` – UI styles
- `app.js` – app logic + MediaPipe FaceMesh
- `manifest.webmanifest`, `sw.js` – PWA install + offline
- `.nojekyll` – disables Jekyll on GitHub Pages

## Notes
- All face analysis runs in your browser. No images are uploaded.
- Works on modern mobile and desktop browsers.
