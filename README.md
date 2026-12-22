# BatMap — GitHub-ready app prototype

This repository contains the exported BatMap UI prototype and its browser runtime. The existing screen designs and visual style have been preserved.

## Project status

This is a **design/browser prototype**, not a complete native Android application. The exported screens are primarily visual mockups; buttons and features such as real mind-map editing, persistent storage, Google Drive backup, app lock, and study workflows may need implementation before production use.

## Files

- `index.html` — GitHub Pages entry point (Home screen)
- `Main.dc.html` — Home screen
- `Map.dc.html` — Mind map screen
- `NewEditor.dc.html` — Editor screen
- `Note.dc.html` — Node note screen
- `Backup.dc.html` — Backup screen
- `Themes.dc.html` — Theme selection screen
- `Study.dc.html` — Study mode
- `Templates.dc.html` — Templates screen
- `Focus.dc.html` — Focus mode
- `More.dc.html` — Lock and widget screen
- `Sidebar.dc.html` — App menu
- `Artboard-a9t7.dc.html` — Additional artboard
- `canvas.json` — Exported canvas layout data
- `_runtime/` — Runtime scripts required by the exported screens

## Run locally

Use a local web server from this folder, then visit `http://localhost:8000`:

```bash
python3 -m http.server 8000
```

## Publish with GitHub Pages

1. Create a GitHub repository (for example, `batmap-app`).
2. Upload all files and folders in this project to the repository root. Keep the `_runtime` folder intact.
3. In GitHub, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and `/ (root)`, then save.
6. GitHub Pages will provide a public website URL after deployment.

## Android app note

GitHub Pages hosts the browser prototype as a website. To produce an installable Android APK or Play Store release, the UI must be packaged in an Android project (such as a WebView/PWA wrapper) and app functionality, storage, permissions, and release configuration must be tested separately.
