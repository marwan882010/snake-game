# Snake Game — installable web app (PWA)

## Files
- `index.html`: game
- `manifest.json`: install name, icon, app appearance
- `service-worker.js`: offline cache
- `icon.svg`: app icon
- `README.md`: project overview
- `EXPLANATION.md`: walkthrough of the game code

## Install on phone
The game must be served from a secure web address (HTTPS) or localhost for PWA installation. A file opened directly (`file://`) is not installable as a PWA.

A simple route:
1. Upload the project files to a hosting service that provides HTTPS (for example, GitHub Pages, or another trusted static hosting service).
2. Open the published HTTPS address on your phone.
3. Android / Chrome: menu (⋮) → `Install app` or `Add to Home screen`, depending on browser.
4. iPhone / Safari: Share button → `Add to Home Screen`.

The project itself does not request contacts, camera, microphone, location, or account credentials. It stores only the best score locally with browser `localStorage`. The service worker caches the game files for offline use after the first successful load.

## Security tips
- Only upload the files to a hosting provider you trust.
- Use HTTPS.
- Don't add scripts, tracking, or permissions you don't understand.
- Don't enter passwords or personal information into the game.
- The offline service worker only caches this project's listed files and same-origin GET requests.
