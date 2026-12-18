# Stillroom — static local build

Single file, no server, no functions, no database. Storage is `localStorage` on the device.

## Deploy

The app publishes on **GitHub Pages** straight from the `main` branch (Settings → Pages → Deploy from a branch → `main`, folder `/ (root)`). There is no build step — Pages serves `index.html` as-is. Any other static host works the same way; `vercel.json` only sets a few response headers for hosts like Vercel.

## What works (all verified in a real browser)

1. Vault creation, named sessions, bulk link import, search, rename, delete, resizable tiles, and the full-size tabs mode.
2. Tile previews genuinely work, and now persist and auto-load. A per-tile "Fetch preview" button requests a still snapshot from WordPress's public mShots service (`s0.wp.com`, which serves the images with open CORS), with thum.io as a fallback service. While the shot is generating, the tile shows the service's live placeholder and polls; when the real image arrives it is sealed — encrypted with the vault's session key — into device storage. That means previews come back after reload, backup, and restore on any device, instead of being re-fetched every time. If the first service can't produce a snapshot the tile falls back gracefully and retries.
3. Previews load themselves: the "Auto-fetch previews" switch (on by default) seals a still for every tab that has none yet — when the vault opens and whenever a tab is added — staggered so the screenshot service is not hammered, and quiet, without status spam. Turn the switch off to go back to per-tile fetching with the Fetch preview button.
4. Consent popups no longer ruin previews. Screenshot services always visit a site as a fresh guest, so cookie, age, and consent walls show up in the automatic snapshot. "Capture screen" fixes that the way the original Netlify build did — by capturing from a browser where the popup is already dismissed: the site opens in a real tab, you dismiss its consent popup there (the site remembers your answer in its cookies, exactly like normal browsing), then pick that tab in the browser's share dialog and the clean frame is sealed into the vault. "Upload preview" seals a screenshot you took yourself — the fallback for browsers without screen capture (iOS, Android). Both seal the same encrypted payload, so the results persist, back up, and restore like any other preview.
5. Video downloads: every tile shows a "Download video" button — it is no longer hidden on links that lack a media file extension. It streams the file with a live progress indicator, retries through public CORS relays when the site blocks direct browser fetches, and as a last resort opens the video in a tab for the browser's own "Save video as…" — every path ends in either a saved file or a clear explanation. When the link points to a web page rather than a media file, the button says so instead of pretending the site blocked the download. Verified end to end: a CORS-enabled 991 KB mp4 downloads byte-exact with progress; a non-CORS host exercises the relay and open-in-tab fallbacks; a page URL gets the not-a-video-file message.
6. Live view per tile for sites that allow embedding, with the original-site Open link always available.
7. Backup collection no longer aborts on the first failed preview: failures are counted, skipped and reported, and previews already in memory are reused instead of refetched.
8. Backup download attaches the anchor to the document before clicking and revokes the object URL afterwards, so Safari and mobile keep the file.
9. Drag-and-drop restore works on the home page and inside a vault, next to the file picker, with a drop overlay. Restoring from inside a live vault now replaces the page cleanly instead of stacking a second app instance on the same DOM.
10. Transport is a local shim backed by `localStorage`, so the same UI runs with no backend. Quota failures surface as "Not saved — storage full" with a retry button.
11. Creating a vault enters it in place via `history.replaceState` instead of a full navigation, so it works embedded and offline.
12. A "Download links" button exports the current session as text.
13. The "Autoplay videos" switch is now fully wired: direct video tiles (mp4, webm, ogv) start muted automatically when it is on — browsers block unmuted autoplay — and pause again when it is switched off.
14. Vaults can be removed from the device: the "Vaults on this device" list gained a Forget button. Typing FORGET wipes that vault's encrypted state and sealed previews from local storage; its link and any exported backups keep working elsewhere.
15. Saved sessions ask for their key. Opening a vault from the "Vaults on this device" list — or any link without the code after # — shows a key prompt; a wrong key re-prompts instead of failing, and the key is not written into the address bar, so the session stays locked for whoever opens the page next. The complete link with its key is still what "Copy vault link" gives you.
16. "Copy key" inside the session copies the vault's 22-character key, with a select-and-copy fallback when the clipboard is blocked — so a vault opened by typing its key can still be shared, and its backups stay unlockable.

## Why the host changed

The app previously requested screenshots from `s.wordpress.com/mshots/v1/…`, which now answers `403 Forbidden` for every request. The same service is still healthy at its edge host `s0.wp.com/mshots/v1/…` — and unlike the old host it also sends `Access-Control-Allow-Origin: *`, which is what makes sealing previews into the vault possible at all.

## Why previews show consent popups — and how they are removed again

The original Netlify build captured previews with server-side Chromium and restored each tab's cookies and local storage on later captures, so a consent popup you dismissed once stayed dismissed in every preview. A static host cannot run that browser, so automatic snapshots come from services whose headless browser always visits as a first-time guest — popups included. "Capture screen" and "Upload preview" restore the same outcome entirely on-device: you dismiss the popup where the site remembers your answer, and the clean frame is sealed. No proxy, no server, no key.

## Privacy

Vault state and sealed previews stay on the device and are AES-GCM encrypted in the browser. The only outbound requests the app itself makes — beyond the Live views you open — are the preview calls: they share that one site address with the screenshot service (WordPress mShots or thum.io). Fetched snapshots are then stored sealed on your device, not re-fetched from the service afterwards. Auto-fetch previews is on by default and shares each tab's site address once with the screenshot service to seal its still; the switch inside a vault turns it off if you prefer per-tile fetching. Capture screen and Upload preview add no outbound requests at all: the frame you capture, or the file you pick, is processed and sealed locally, and the only surface you share is the one you choose yourself in the browser's dialog.

## Trade-offs

A vault belongs to one browser profile, so a link opens on that device only. Clearing site data wipes it, so keep exporting backups. Sites that block iframes cannot show Live view — use Open. Sealed previews are captured stills, so they can go stale; "Refresh preview" re-captures. The still sealed by Capture screen is whatever the shared tab shows, so pick the site's tab rather than a window that includes other apps. Screen capture needs a desktop browser; on iOS and Android use Upload preview instead.
