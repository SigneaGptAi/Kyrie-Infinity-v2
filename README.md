# KYRIE ELEISON INFINITY — V1.0

A modular, static-first web application. This starter is deliberately independent of the user's existing repositories and projects.

## Run locally
- Open `index.html` for basic use. Camera and service-worker features generally require HTTPS or `localhost`.
- Recommended: `python -m http.server 8080` from this folder, then open `http://localhost:8080`.
- Deploy the folder contents to a new GitHub Pages repository. Do not overwrite any existing project.

## Included modules
1. FLAVIUS AI — local notes shell (no AI provider connected)
2. INFINITY LIBRARY — local collection notes
3. FLAVIUS AR — WebXR capability check
4. MIL CAMERA — browser camera preview (permission required)
5. INFINITY SCHOOL — study goals / notes
6. SIGNEA BUSINESS — project and next-action notes
7. GLOBAL CONNECT — locally stored contacts (not online messaging)
8. SONORA — local audio file player
9. FLAVIUS HOLOGRAM — visual demo scene (not a physical hologram)
10. BLACK EYE OS — basic privacy/status panel, not OS security software
11. INFINITY CLOUD — JSON export/import backup (local only; not cloud sync)
12. INFINITY CONTROL — language and local data controls

## Languages
Romanian, English, Italian, Spanish and French are included. Other languages fall back to English until translations are added. "All languages" is not a finite language list; add translations in `LANGS` inside `app.js`.

## Data and privacy
- User content is stored in browser `localStorage`.
- Export backups regularly. Browser data can be lost when site data is cleared.
- No account system, remote database, AI API, cloud sync, messaging backend or analytics is configured.
- Never put private API keys in client-side JavaScript. Real AI integration must use a secure server-side proxy and authentication.
- Camera access is user-initiated and browser-permission based. The app does not access hidden or unauthorized cameras.

## Preservation rule
This project is a separate new build. It does not modify, delete, replace or import files from existing projects. Keep the original repositories intact and deploy this as a new repository, for example `Kyrie-Eleison-Infinity`.

## Next engineering stages
- Add automated tests and accessibility review.
- Add a backend (authentication, database, encrypted backups) before multi-device sync.
- Add server-side AI provider integration.
- Add validated WebXR experiences and device-specific AR support.
- Add media capture/storage only after explicit user permission and clear retention controls.
