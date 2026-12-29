# GamePix launch

[Planning index](README.md) · [Storefront v2 rollout](storefront-rollout.md) · [Game repo: GamePix release guide](https://github.com/Globulation2/glob2/blob/master/docs/releases/gamepix.md) · [Game repo: web portals](https://github.com/Globulation2/glob2/blob/master/docs/releases/web-portals.md)

[GamePix](https://www.gamepix.com/) is a web games platform owned by Xsolla. It hosts HTML5 games in an iframe on its own site.

## Status — 2026-12-23

| State | GamePix |
| --- | --- |
| Submitted for review | 0.11.9.3, 2026-11-29 |
| Approved | 2026-11-30 15:39 UTC (mail: mobile usability and SDK integration approved; limited channels for 7–14 days, then full distribution) |
| Publicly live | Yes: https://www.gamepix.com/play/globulation-2, read 2026-12-23 (release date 2026-11-30, rating 6 from 4 votes) |

The earlier steps follow.

Done:
- Outreach answered.
- Developer account registered by the owner.
- Upload built in CI and verified in GamePix's Testing Toolkit.
- Terrain defect found and fixed in the game.
- Listing copy approved.
- Draft game entry created and its Info settings saved.

Blocked:
- **The next game release.** It carries the terrain fix ([#1932](https://github.com/Globulation2/glob2/pull/1932)). The owner is holding the patch release for other fixes.
- **GamePix's answers** on links and online play.
- **The owner's decision on ads on web portals.**
- **The owner's decision on Allow distribution**, which GamePix turned on by default.
- **The rest of the entry:** a build.

## Game entry created — 2026-11-26

At the owner's instruction ("Yes, create it"), the coordinating agent created the draft entry on the dashboard. Nothing was submitted for review.

**Create New Game** saved:
- title "Globulation 2";
- main tag `strategy`, plus `war`, `city-building`, `management` and `simulation`;
- the approved 449-character description;
- Game Jam: None.

The dashboard reported "Game successfully created!". The entry is Game Id `BL8O73` at <https://my.gamepix.com/games/globulation-2>.

**Info tab**, saved and verified after a fresh reload:
- Orientation: All.
- Desktop friendly and Mobile friendly: on.
- Game engine: Other. The game is C++ compiled to WebAssembly, and none of the listed engines fit.
- SDK integration: on.
- Multiplayer SDK integration: off.
- Allow distribution: on. This was GamePix's default and was left unchanged. It lets GamePix syndicate the game to third-party sites, and is an open owner decision.

**The other tabs**, as observed and not yet filled:
- **Assets:**
  - Icon: 256×256, at most 1 MB, JPG or PNG.
  - Cover: 1360×850, at most 1.5 MB, JPG or PNG.
- **Editorial:**
  - Description: done.
  - How to Play – Instructions: required, up to 500 characters, controls first, organised by platform.
  - Custom Sections: optional, titles up to 35 characters, content up to 350.
  - Video: optional, a YouTube or Vimeo link to footage that belongs to us.
  - FAQs: optional, questions up to 80 characters, answers up to 150.
- **Build:**
  - Either upload a `.zip` or `.gpx` with `index.html` at the root, up to **2 GB**, or set a Game URL.
  - A preview link valid for 24 hours can be generated.
- **Submit for review:** not touched.

**Proposal, not decided.** The Build tab's Game URL option would let us host the GamePix package ourselves, next to the browser release, so each release updates GamePix automatically. That is the itch-style automation the owner asked for. It needs two things: a hosting location serving the GamePix package, and GamePix's confirmation that URL-hosted games are allowed under their relative-path rule.

## Defect found and fixed — 2026-11-26

In the Testing Toolkit, terrain drew as flat colour. The same happened on the live direct browser build at <https://storage.googleapis.com/glob2-browser/index.html>. Both use the single-threaded browser runtime, which runs on any host without cross-origin isolation headers. The HD terrain mask builder tried to start worker threads, which that runtime cannot create. The terrain then fell back to flat colour for every material.

[#1932](https://github.com/Globulation2/glob2/pull/1932) builds the masks on the main thread when threads are unavailable. It merged on 2026-11-26, and the master fast gate passed on the first commit that includes it. A local single-threaded web build showed textured grass, sand and water in the menu and the introduction map. The fix reaches players with the next release; no patch release has been cut.

## Testing Toolkit verification — 2026-11-26

The owner uploaded the CI-built `glob2-0.11.8.1-gamepix.zip` to the dashboard's SDK Testing Toolkit. That is a test harness only: no game entry is created and nothing is submitted.

- GamePix served the files from `test.builds.gamepix.com` (Amazon S3). They returned HTTP 403 for a few minutes after the upload, then loaded.
- The game reached the introduction map inside the toolkit's frame.
- The toolkit's debug console logged:
  - `LOADING` 1 to 100;
  - `LOADED` and `GAME_START`;
  - `FIRST_INTERACTION`, which the SDK sends itself;
  - `PAUSE` and `RESUME` from the toolkit's manual buttons.
- Not verified: that audio actually goes silent during pause. The game runs in a cross-origin frame, so this needs listening with the toolkit's audio-stop tab.
- The test host sends no COOP/COEP headers, so players on GamePix get the single-threaded runtime.

## Release pipeline — 2026-11-26

Work in the game repository. Every browser release now also produces the GamePix upload.

| Change | What it does |
| --- | --- |
| [#1924](https://github.com/Globulation2/glob2/pull/1924) | `gamepix` job in `browser-release.yml`; `package-gamepix.py` repackages the verified browser release; `gamepix.js` reports loading and silences audio on pause |
| [#1925](https://github.com/Globulation2/glob2/pull/1925) | Packages with the workflow's own script, so older tags work; a `publish` switch builds uploads without replacing the live browser game |
| [#1926](https://github.com/Globulation2/glob2/pull/1926) | Generalised into `package-portal.py` for every web portal; the GamePix profile enforces the 200 MB Testing Toolkit limit (the game Build tab accepts up to 2 GB) |
| [#1927](https://github.com/Globulation2/glob2/pull/1927) | Portal mode: GamePix builds run with external links and online sign-in turned off |
| [#1931](https://github.com/Globulation2/glob2/pull/1931) | Closed as superseded by #1926 |

Test run: [browser-release 45852515327](https://github.com/genixpro/glob2-release/actions/runs/45852515327), tag `v0.11.8.1`, `publish=false`. It built `glob2-0.11.8.1-gamepix.zip` (132 MB, 494 files), which passed the packager's verification. The live browser game was not touched.

GamePix documents no upload API, so each release's zip is uploaded on the dashboard by hand. A third-party tool that scripts the dashboard's private endpoints exists; it was not used.

## Developer account — 2026-11-26

The owner registered on [my.gamepix.com](https://my.gamepix.com/) on 2026-11-26. The dashboard asks for payment settings. Payment details and agreements are the owner's to complete, and no agent entered them.

The **Create New Game** form has these fields:
- Title.
- An optional Game Jam, which can't be changed after creation.
- A main tag, plus up to four more chosen from about 150 GamePix tags.
- A description of 100 to 500 characters that must explain the controls.

GamePix writes the public game page from these. Its [OpenTTD page](https://www.gamepix.com/play/openttd) shows the result: a GamePix-written description, features, "How to play", FAQs, five tags, platform and orientation.

## Platform terms and requirements

Read on 2026-11-26 from [developers](https://partners.gamepix.com/developers), [submission guidelines](https://partners.gamepix.com/guidelines/submission) and the [JavaScript SDK guide](https://partners.gamepix.com/sdk/doc/javascript).

**Terms**
- 50% revenue share on net revenues.
- Non-exclusive.
- Optional "Allow Distribution" to third-party sites.

**SDK**
- `GamePix.events.on('pause')` and `on('resume')` are required, and the pause handler must mute audio.
- `GamePix.lifecycle.loaded()` and `gameStart()` are required in manual lifecycle mode; `loading(percent)` is recommended.
- Only the GamePix and Xsolla SDKs are allowed.

**Content and packaging**
- Files load by relative path.
- Banned: external links (including privacy-policy links), external analytics, external ads and system popups.
- Complete games only.
- The game must fit an iframe of at least 640×480 and pause only on page visibility changes.

**Storage**
- Only `localStorage` is synced; IndexedDB is not.

**Ads**
- Interstitials only between levels, never on a timer or during play.
- Rewarded ads must say what they give.

**Observed in use, not in the docs**
- Testing Toolkit uploads must be a zip of up to 200 MB with `index.html` at the root. The game's Build tab, seen after the entry was created, accepts `.zip` or `.gpx` up to 2 GB.
- Test uploads stay up for 24 hours.

## Inbound outreach — 2026-11-26

GamePix invited the project to publish after seeing the [itch.io page](https://genixpro.itch.io/globulation-2). The owner chose to proceed. A reply sent the same day said the project is on board and building a release pipeline, and asked about seven topics:

1. External links: a privacy-policy link, the Discord community and the GPL source-code link.
2. Online play and accounts on our own servers, and whether Xsolla Login is required.
3. Upload format and size limits.
4. Whether GamePix can serve COOP/COEP headers for the multi-threaded runtime.
5. Save storage: synced `localStorage` limits against our IndexedDB saves.
6. An upload API for CI, and whether every update is reviewed again.
7. Languages beyond the ten `GamePix.lang()` lists.

No answer yet. A colleague copied on the thread is out of office until 2026-11-30. Record the answers here when they arrive. The dashboard has since answered most of question 3. The Testing Toolkit takes a zip of up to 200 MB with `index.html` at the root. The game's Build tab takes a `.zip` or `.gpx` of up to 2 GB, or a Game URL.

## Listing

Status: **approved by the user on 2026-11-26** ("Use draft A"). Nothing has been entered on the dashboard. The copy is built from the storefront-v2 [English source](../translations/en.md) and limited to the claims [storefront v2 claims](../facts/storefront-claims.md) marks safe for browser play. It is narrowed further to what the GamePix build contains.

The form warns: "Do not copy from other websites. Original content helps your game get more traffic." The description is therefore new wording of approved claims, not storefront-v2 text pasted in.

### What the GamePix build contains

The GamePix package runs with portal mode `{externalLinks: false, onlineSignIn: false}`:

- **No online play.** Play online, Settings → Online and online map links are hidden, so ranked, casual, rooms and cross-play are not claimed.
- **No external links.** No website, Discord or source-code link is claimed.
- **No LAN and no MCP AI co-play:** neither is in any browser build.
- Single-player against the computer, tutorial, map editor, replays and JavaScript opponents are all present.

Revisit this section when GamePix answers the questions about links and online play.

### Approved copy

**Title:** Globulation 2

The title is unchanged: the storefront rules keep `product_name` on every store except Google Play and Amazon. A subtitle such as "Globulation 2: Colony RTS" was considered for search and not used.

**Main tag:** Strategy games

**More tags (max 4):** War games · City Building games · Management games · Simulation games

The tags follow the game's pillars: fighting rivals, building the colony, running its economy. Alternatives from GamePix's list are Building games, Battle games and Tycoon games. Not used:

- Multiplayer games: there is no online play in this build.
- Vibe Coded Games: misleading for a volunteer project started in 2001.

**Description (449 characters):**

> Grow a colony of globs and win the fight for land in this real-time strategy game. You decide what to build and where to send workers and warriors; your globs gather, build, eat and fight on their own. Keep the colony fed, train an army and take on 8 computer opponents across 23 maps and 67 random landscapes. Mouse: left-click to build and place flags, right-click to cancel, wheel to zoom, arrow keys to scroll. Touch: drag to pan, pinch to zoom.

The controls match the game's desktop and touch control documentation. An alternative leading with "Command a whole colony, not single units" was offered and not chosen.

### How to Play and art (2026-11-26)

Status: **approved by the owner** ("Approve and add") and **saved on GamePix**. The coordinating agent typed How to Play into the Editorial tab; the saved text matched the draft exactly (497 characters), and GamePix answered "Successfully updated!". The owner uploaded the icon and cover on the Assets tab, because the agent's browser cannot open a file picker. After a fresh reload the tab read "Assets: icon, cover". GamePix stores re-encoded WebP renditions (`gdn.gamepix.com/games/globulation-2/draft/`), so the check was by pixels, not bytes: the 256 px icon rendition differs from our file by under 0.1/255 per channel on average, and the 320 px cover rendition by under 1/255. Those differences are WebP recompression; they are the same images.

**How to Play – Instructions (497 of 500 characters).** GamePix asks for controls first, grouped by platform, then a short hint. The desktop controls come from the website's [control reference](https://glob2.online/learn/reference-controls/) and [controls and HUD](https://glob2.online/learn/controls-and-hud/) guides, observed on 2026-11-18 in the public browser build. The mobile controls come from the game's touch-controls documentation, and the bottom toolbar was seen in the serial web build on 2026-11-26.

    Desktop
    - Left-click: select a glob or building, or place the chosen building or flag
    - Right-click: cancel the tool or clear the selection
    - Arrow keys or minimap: move the view. Wheel: zoom
    - P: pause. Esc: game menu
    - Shortcuts: B then I builds an inn, F then E places an exploration flag

    Mobile
    - Tap to select or place. Drag to pan, pinch to zoom
    - Build, Flags and Tools buttons sit at the bottom

    Hint: play the 10-lesson Tutorial first, and keep inns full of food before training an army.

**Icon:** [`gamepix-icon-256.png`](../assets/storefront/icon/gamepix-icon-256.png), 256×256 PNG, 24 KB (limit 1 MB). It is the storefront-v2 Google Play icon (purple `#2B1C42`) downscaled. Recorded in the [icon manifest](../assets/storefront/icon/manifest.json).

**Cover:** [`gamepix-cover-1360x850.jpg`](../assets/storefront/key-art/derivatives/gamepix-cover-1360x850.jpg), 1360×850 JPEG, 677 KB (limit 1.5 MB). It was added to the [key-art build script](../assets/storefront/key-art/build-assets.py) as a derivative of the recommended "Shoreline colony" plate: real in-engine captures, the wordmark on the water. Every other derivative and concept rebuilt byte-identical, and the [key-art manifest](../assets/storefront/key-art/manifest.json) records it.

### Claims left out, and why

| Claim | Reason |
| --- | --- |
| "No ads" | True of the game, but GamePix shows its own ads around the game and earns from them. Open decision: ads on web portals. |
| "No in-app purchases", "Free" | True, but GamePix already presents every game as free, and the characters are better spent on gameplay and controls. |
| Online play, ranked, rooms, cross-play | Hidden by portal mode on GamePix. |
| Open source, GPL, since 2001/2004 | True, but GamePix bans external links, so players can't follow it to the source. The GPL source offer goes in the in-game credits. |
| 45 languages | True, but GamePix's own language list has 10; the game picks the player's language itself. |
| Map editor, replays, tutorial, JavaScript opponents | True for this build; left out for length. Candidates if GamePix offers a longer field after the game is created. |

## Review history

- **2026-11-28:** the owner uploaded the 0.11.9.1 GamePix zip; release submitted for review (see [web-portal-rollout](web-portal-rollout.md)).
- **2026-11-29, about 18:15–18:35 UTC: replaced with 0.11.9.3.** The owner asked to pull the in-review build and update it. Submitted builds turn out not to be locked: the Submit for Review tab has a "Cancel review" button, which returns the release to draft ("Your game will go back to draft so you can fix it") and reopens the Build tab's upload. On the owner's "Yes, cancel and resubmit", Claude cancelled the review. The owner uploaded `glob2-0.11.9.3-gamepix.zip` (117 MB, browser-release run 46268057543), and it processed to a new version code. In the GamePix preview player the game loads with textured terrain and starts the first-visit lesson, and the SDK log shows Loading (to 100), Loaded and Game start. Claude replaced the release notes with 0.11.9.3 notes (memory use, terrain glitch fixes; links and online sign-in still hidden), left the description and controls unchanged, and submitted: "Game in review!". The cancellation gave up about a day of queue position.
- **2026-11-30 15:39 UTC: approved.** GamePix mailed "Globulation 2 game has been approved". The mail was first read on 2026-12-23; the public page was live on that date. The dashboard was not read (signed out).
- **2026-12-24, about 00:25 UTC: dashboard read (read only).** The owner signed in to my.gamepix.com in Chrome. Game BL8O73: Status **LIVE**, Distribution "GamePix.com and partner websites", updated 2026-11-30. Dashboard, last 30 days: **1 game played** (2026-12-04, mobile, Austria), revenue 0.00 €. Reports (12 months) is empty. A "Payment notice" dialog asks the partner to update payment settings before any payout can be processed; it was dismissed and left for the owner. The public page shows 4 votes, so the play count may undercount or lag.
- **2026-12-24: asked GamePix outreach about the missing traffic.** **Approval:** the owner reviewed the draft and said "Send it". Sent as a reply on the "Globulation 2 on GamePix" thread to the Xsolla outreach contact who invited the game, with his colleague in copy. It reports 1 play in 30 days and asks whether the game is surfaced anywhere, what we could change (cover, tags, category, build), and whether a feature or new-games slot is possible. The questions from 2026-11-26 (upload API, links, saves) remain unanswered and were not repeated. Next: check mail for a reply.
- **2026-12-24: GamePix replied; thanks sent.** The business developer at Xsolla answered that all new games go through the recommended section, that the pipeline is long so a game can wait some time for its turn, and that user acquisition campaigns start in January. He suggested no changes to the cover, tags, category or build. **Approval:** the owner asked for a short thank-you reply; sent the same day on the thread, with no new questions. Next: read the dashboard stats again in late January 2027.
- **2026-12-28, about 20:11 UTC: 0.11.10.0 submitted for review.** The owner added `glob2-0.11.10.0-gamepix.zip`; it processed to a new version code. In the GamePix preview player the game loads 0.11.10.0 with textured terrain, online play is hidden, "Report a problem" has no outside link, a custom match starts, and GamePix's pause and resume reach the game. The log shows Loading (to 100), Loaded and Game start. It also warns that `soundOn`/`soundOff` are not declared; the adapter mutes on `pause` instead and is unchanged since the approved 0.11.9.3. Silence was not checked by ear. "What's new" is set to "Build or game URL" with 0.11.10.0 release notes; listing text and images are unchanged. The dashboard answered "Game in review!". 0.11.9.3 stays live until approval.
- **2026-12-29 12:18 UTC: 0.11.10.0 approved.** GamePix mailed "Globulation 2 game has been approved!". Checked about 14:12 UTC: the public page runs 0.11.10.0 (version shown on its main menu).

## Open decisions and next steps

1. **Ads on web portals.** The storefront copy says "No ads", but GamePix earns only from ads around and between plays. Either the portal copy stays silent on ads, as it does now, or the portals are reach-only. Showing GamePix ads between matches would also need a game hook. Owner decision.
2. **GamePix's answers.** Their answers on links and online play may change the portal-mode switches and the listing's claims.
3. **Next release.** Re-test its zip in the Testing Toolkit: textured terrain, and audio silence on pause, checked by ear.
4. **Allow distribution.** It is on by GamePix default and lets GamePix syndicate the game to third-party sites. Owner decision.
5. **How to Play copy.** Saved. The description also carries the controls; it could drop them to free characters for gameplay. Owner decision.
6. **Icon and cover.** Uploaded and verified on 2026-11-26.
7. **Build.** After the next release with #1932, either upload that release's zip or switch to a Game URL (see the proposal above). Re-test in the Testing Toolkit first.
8. **Submission.** 0.11.10.0 approved 2026-12-29 and live. A submitted build is not locked: "Cancel review" returns it to draft. Submit only a build that has passed the Testing Toolkit and includes #1932.
