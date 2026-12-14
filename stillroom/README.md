# Stillroom — static local build

Single file, no server, no functions, no database. Storage is `localStorage` on the device.

## Deploy

Import this repository into Vercel (or use any static host). Nothing else is needed; there is no build step — Vercel serves `index.html` as-is. `vercel.json` only sets a few response headers.

## What works (all verified in a real browser)

1. Vault creation, named sessions, bulk link import, search, rename, delete, resizable tiles, and the full-size tabs mode.
2. Tile previews genuinely work, and now persist. A per-tile "Fetch preview" button requests a still snapshot from WordPress's public mShots service (`s0.wp.com`, which serves the images with open CORS), with thum.io as a fallback service. While the shot is generating, the tile shows the service's live placeholder and polls; when the real image arrives it is sealed — encrypted with the vault's session key — into device storage. That means previews come back after reload, backup, and restore on any device, instead of being re-fetched every time. If the first service can't produce a snapshot the tile falls back gracefully and retries.
3. Live view per tile for sites that allow embedding, with the original-site Open link always available.
4. Backup collection no longer aborts on the first failed preview: failures are counted, skipped and reported, and previews already in memory are reused instead of refetched.
5. Backup download attaches the anchor to the document before clicking and revokes the object URL afterwards, so Safari and mobile keep the file.
6. Drag-and-drop restore works on the home page and inside a vault, next to the file picker, with a drop overlay.
7. Transport is a local shim backed by `localStorage`, so the same UI runs with no backend. Quota failures surface as "Not saved — storage full" with a retry button.
8. Creating a vault enters it in place via `history.replaceState` instead of a full navigation, so it works embedded and offline.
9. A "Download links" button exports the current session as text.

## Why the host changed

The app previously requested screenshots from `s.wordpress.com/mshots/v1/…`, which now answers `403 Forbidden` for every request. The same service is still healthy at its edge host `s0.wp.com/mshots/v1/…` — and unlike the old host it also sends `Access-Control-Allow-Origin: *`, which is what makes sealing previews into the vault possible at all.

## Privacy

Vault state and sealed previews stay on the device and are AES-GCM encrypted in the browser. The only outbound requests the app itself makes — beyond the Live views you open — are the optional, per-tile Fetch preview calls: they share that one site address with the screenshot service (WordPress mShots or thum.io). Fetched snapshots are then stored sealed on your device, not re-fetched from the service afterwards. Fetching stays off by default per tile.

## Trade-offs

A vault belongs to one browser profile, so a link opens on that device only. Clearing site data wipes it, so keep exporting backups. Sites that block iframes cannot show Live view — use Open. Sealed previews are captured stills, so they can go stale; "Refresh preview" re-captures.
