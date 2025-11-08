# Schlafrechner PWA

Simple Sleep Cycle Calculator as Progressive Web App.

## GitHub Pages Deploy

1. Repository auf GitHub erstellen.
2. Dateien hochladen:
   - `index.html`
   - `manifest.webmanifest`
   - `sw.js`
   - `icons/icon-192.png`
   - `icons/icon-512.png`
   - `.nojekyll`
3. In den Repository-Einstellungen:
   - **Pages** öffnen
   - Source: `Deploy from a branch`
   - Branch: `main` (oder `master`), Folder: `/root`
4. Nach dem Build ist die App erreichbar unter:
   - `https://USERNAME.github.io/REPOSITORY/`

## PWABuilder

1. Öffne `https://pwabuilder.com`.
2. Gib deine GitHub Pages URL ein, z.B.:
   - `https://USERNAME.github.io/schlafrechner-pwa/`
3. Checks abwarten:
   - Manifest vorhanden
   - Service Worker gefunden
4. Unter "Packages" erstellen:
   - Android (.aab / .apk)
   - iOS (Xcode-Projekt)
