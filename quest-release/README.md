# Ravenbrook Manor: Quest release kit

Two Quest apps are built from the live web game (https://mrimagemakers.github.io/RavenbrookManor/) with Meta's Bubblewrap tool. Both run the same game, are signed with the same PenGame release key, and open full-screen with no browser bar.

| Store | Package | Price | Members gate | APK |
|---|---|---|---|---|
| Meta Horizon Store | com.pengamepublishing.ravenbrookmanor | $9.99 (paid through Meta) | Skipped | RavenbrookManor-1.0.0-meta-quest.apk (kept private, not in this repo) |
| SideQuest | com.pengamepublishing.ravenbrookmanor.sidequest | Free | PenGame membership, as on the web | downloads/RavenbrookManor-1.0.0-sidequest.apk |

- Listing text, ratings answers and asset tables: `meta/LISTING.md` and `sidequest/LISTING.md`
- Privacy policy: https://mrimagemakers.github.io/RavenbrookManor/privacy.html
- Support: Info@pengamepublishing.com

## How the gate skip works
`index.html` loads `pengame-gate.js` from pengamepublishing.com unless the page is running inside the Meta app. It counts as the Meta app when the page was opened by the app `com.pengamepublishing.ravenbrookmanor`, or when it runs as an installed app (standalone display) from the start address `index.html?store=metaquest`, which only the Meta build uses. A normal browser tab with `?store=metaquest` added still shows the gate.

## Signing key
Fingerprint (SHA-256): `13:B7:C7:70:8A:C2:5E:C7:41:36:A6:99:9F:D5:3F:3E:78:77:52:48:35:99:E8:53:7B:57:91:A8:7A:C7:B5:3E`.
Every update to either app must be signed with this same key. The keystore and its password are kept privately and must never be added to this public repo.

## Digital Asset Links
Both packages are listed in https://mrimagemakers.github.io/.well-known/assetlinks.json (repo `mrimagemakers.github.io`), next to World of Coasters, Queen of the Seas and Nia's Garden.

## Updating the apps
The apps load the game from GitHub Pages, so game changes go live without a new APK. Build a new APK (higher version code, same key) only when the app name, icon, start address or Quest settings change.
