# Hieroglyph Dictionary

Egyptian hieroglyph dictionary (11,000+ words, full Gardiner sign list). Created by Egyptology Lessons (Sami Makhlouf).

Works offline and installs like an app on Android and iPhone. No build step: it is plain static files.

## Screenshots

| Transliteration | Hieroglyphs | English |
|---|---|---|
| ![Transliteration](screenshots/hieroglyphs1.png) | ![Hieroglyphs](screenshots/hieroglyphs2.png) | ![English](screenshots/hieroglyphs3.png) |

| Reminder | More |
|---|---|
| ![Reminder](screenshots/hieroglyphs4.png) | ![More](screenshots/hieroglyphs5.png) |

### Image list

| File | Shows |
|---|---|
| `screenshots/hieroglyphs1.png` | Transliteration tab |
| `screenshots/hieroglyphs2.png` | Hieroglyphs tab |
| `screenshots/hieroglyphs3.png` | English tab |
| `screenshots/hieroglyphs4.png` | Reminder tab |
| `screenshots/hieroglyphs5.png` | More tab |

## Publish with GitHub Pages
1. Put these files at the root of your repository (keep the `icons` and `screenshots` folders).
2. Repository **Settings -> Pages -> Build and deployment**: Source = *Deploy from a branch*, Branch = `main`, folder = `/ (root)`.
3. After a minute the app is at `https://<your-username>.github.io/<repo-name>/`.

## Install on a phone (open the Pages link first, while online)
- **iPhone (Safari):** Share -> **Add to Home Screen**.
- **Android (Chrome):** Menu -> **Install app** / **Add to Home screen**.

After the first visit it works offline.

## Updating
Replace `index.html`, then change `CACHE = "hieroglyph-v1"` in `sw.js` to `hieroglyph-v2` so phones pick up the new version.
