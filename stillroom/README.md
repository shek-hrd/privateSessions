# Stillroom — static local build

Single file, no server, no functions, no database. Storage is `localStorage` on the device.

## Deploy

Upload `index.html` as the site file (Tiiny or any static host). Nothing else is needed; there is no build step.

## What works (all verified in a real browser)

1. Vault creation, named sessions, bulk link import, search, rename, delete, resizable tiles, and the full-size tabs mode.
2. Tile previews now genuinely work on a static host. A per-tile "Fetch preview" button requests a still snapshot from WordPress's public mShots service. While the shot is generating, the tile auto-refreshes and swaps in the real image; the flag lives in the encrypted vault state, so previews come back after reload, backup, and restore on any device. If the service is unreachable the tile falls back to its placeholder with a note and retries on the next load.
3. Live view per tile for sites that allow embedding, with the original-site Open link always available.
4. Backup collection no longer aborts on the first failed preview: failures are counted, skipped and reported, and previews already in memory are reused instead of refetched.
5. Backup download attaches the anchor to the document before clicking and revokes the object URL afterwards, so Safari and mobile keep the file.
6. Drag-and-drop restore works on the home page and inside a vault, next to the file picker, with a drop overlay.
7. Transport is a local shim backed by `localStorage`, so the same UI runs with no backend. Quota failures surface as "Not saved — storage full" with a retry button.
8. Creating a vault enters it in place via `history.replaceState` instead of a full navigation, so it works embedded and offline.
9. A "Download links" button exports the current session as text.

## Privacy

Vault state and sealed previews stay on the device and are AES-GCM encrypted in the browser. The only outbound request the app itself makes — beyond the Live views you open — is the optional, per-tile Fetch preview: it shares that one site address with the WordPress screenshot service. It is off by default.

## Trade-offs

A vault belongs to one browser profile, so a link opens on that device only. Clearing site data wipes it, so keep exporting backups. Sites that block iframes cannot show Live view — use Open. Fetched previews are re-fetched images rather than stored copies: the screenshot service offers no CORS, so the image cannot be sealed into the vault locally; the flag in the vault state is what persists.
