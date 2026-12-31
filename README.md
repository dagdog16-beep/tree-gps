# Tree GPS v2.2 — one tap and it runs

**Free for everyone — صدقة جارية / sadaqa jariya.**

## Open it (one tap)
Open the hosted address on the phone and tap **Install app — one tap**
(iPhone: Share → Add to Home Screen). After that it opens from the
home screen in one tap, works offline, and GPS works because the
hosted page is HTTPS. Tap **Locate me**, name the tree, tap
**Add tree here (GPS)**.

## Publish once (only on Ali's word)
1. Create a GitHub repository and upload these 4 files to its root:
   `index.html`, `sw.js`, `manifest.webmanifest`, `icon.svg`
   (this README is not needed by the app).
2. Repository Settings → Pages → deploy from branch (main, / root).
3. Open `https://<user>.github.io/<repo>/` on the phone — done.

Honest limit: publishing itself needs those GitHub steps once, by a
person with the account; no file can publish itself. After that,
running it is one tap.

## Honest limits
- No server, no account. Trees are saved on the phone itself
  (IndexedDB in that browser); clearing browser data or changing
  phone erases them — export the JSON backup regularly.
- GPS accuracy depends on the phone and sky view; the app shows the
  accuracy before saving and warns above ±50 m.
- Navigate opens the phone's maps app (Apple Maps on iPhone);
  there is no map inside the app itself.

Picture-first: big icon buttons, colour status, photo-first list, minimal words — made for a user who reads little.
