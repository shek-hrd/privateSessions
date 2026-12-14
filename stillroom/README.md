# Stillroom — static local build

Single file, no server, no functions, no database. Storage is `localStorage` on the device.

## Deploy

Upload `index.html` as the site file (Tiiny or any static host). Nothing else is needed; there is no build step.

## What changed from the Netlify build

1. Backup collection no longer aborts on the first failed preview. Failures are counted, skipped and reported, and previews already in memory are reused instead of refetched.
2. Backup download attaches the anchor to the document before clicking and revokes the object URL after 4s, so Safari and mobile keep the file.
3. Drag-and-drop restore works on the home page and inside a vault, next to the file picker, with a drop overlay.
4. Transport moved from the `/api` endpoints to a local shim backed by `localStorage`, so the same UI runs with no backend. Quota failures surface as "Not saved — storage full".
5. Tiles render placeholders by default rather than firing every iframe at once, with Live view per tile and a global toggle.
6. Creating a vault enters it in place via `history.replaceState` instead of a full navigation, so it works embedded and offline.
7. Added a "Download links" button that exports the current session as text.

## Trade-offs

A vault belongs to one browser profile, so a link opens on that device only. Clearing site data wipes it. Capture needs a server, so tiles show placeholders unless a backup carried previews. Keep exporting backups.
