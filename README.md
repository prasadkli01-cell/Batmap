# BatMap

Mobile-first mind-mapping app sketches designed on a 390×844 canvas with a dark-navy and gold theme (`Sora`).

## Live Preview (GitHub Pages)

1. Upload all files from this folder (including `.nojekyll` and `_runtime/`) to your GitHub repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose `main` and `/ (root)`, and click **Save**.
4. Open the generated GitHub Pages URL to browse and interact with all screens via `index.html`.

> **Important:** Keep the `.nojekyll` file in the root of your repository. Without it, GitHub Pages ignores folders starting with `_` (like `_runtime/`), which are required to render the `.dc.html` screens.

## Screens

| # | Screen | File | Notes |
|---|--------|------|-------|
| 1 | Home | `Main.dc.html` | Map list, search bar, backup status, `+ New map` |
| 2 | Mind map | `Map.dc.html` | Interactive drag-and-snap nodes, 8 shapes, connectors, Tidy/Random layout |
| 3 | Node note | `Note.dc.html` | Note body, checklist, attached image slot, actions |
| 4 | Backup | `Backup.dc.html` | Google Drive status, OneDrive/Dropbox placeholders, backup toggles |
| 5 | Themes | `Themes.dc.html` | Midnight gold, AMOLED black, Gold comic, Clean light, Blueprint |
| 6 | Study mode | `Study.dc.html` | Flashcard review UI with Again / Got it buttons |
| 7 | Templates | `Templates.dc.html` | Exam revision, Project plan, Video script, Blank map |
| 8 | Focus and voice | `Focus.dc.html` | Branch dimming and voice capture trigger |
| 9 | Lock and widget | `More.dc.html` | PIN/fingerprint lock and daily idea home widget preview |
| 10 | New editor *(approve)* | `NewEditor.dc.html` | Dotted canvas, top bar, floating zoom/lock stack, bottom toolbar |
| 11 | Sidebar *(approve)* | `Sidebar.dc.html` | Slide-out drawer linking to tools and backup actions |

## Local Viewing

Start a local web server in this folder and open `index.html`:

```bash
python3 -I -m http.server 8000
```

Then visit `http://localhost:8000` in your browser. Opening `.dc.html` files directly with `file://` may be blocked by browser security rules.

## Project Files

- `index.html` — Interactive gallery viewer for all screens
- `*.dc.html` — Individual app screen sketches (plus `Artboard-a9t7.dc.html` from Page 2)
- `canvas.json` — Canvas layout metadata (pages and artboard coordinates)
- `_runtime/` — Local React runtime required by the `.dc.html` files
- `.nojekyll` — Ensures GitHub Pages serves `_runtime/` properly
