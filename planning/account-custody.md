# Shared custody of platform accounts

[Planning index](README.md) · [Task ledger](tasks.md)

Goal: no store, portal or hosting account depends on a single person. Long-standing maintainers who already share the GitHub organization should also hold admin or caretaker access to the platform accounts, so the project can still ship, answer reviews and recover listings if any one of us becomes unavailable.

## Request sent — 2026-12-10

On the owner's instruction, an email titled "Shared custody of our store and platform accounts" went to the glob2-devel mailing list on 2026-12-10, CC'ing Stéphane Magnenat (GitHub `stephanemagnenat`), Leo Wandersleb (`Giszmo`) and Kyle Lutze (`kylelutze`). It was sent from the owner's genixpro Gmail account, not the bradley.allen.arsenault address used for earlier glob2-devel posts, so the list may hold it for moderation. Gmail message ID `1a260a2bc7fb7b02`.

The email asks each of the three whether they are willing to be added as admin or caretaker on these accounts. It asks them to reply off-list with the email address their invites should go to.

- Apple App Store Connect (iOS/iPadOS and Mac)
- Google Play Console
- Microsoft Partner Center (product `9PH4FCRMX19F`)
- Epic Games Store (Epic Developer Portal)
- Amazon Appstore
- Snap Store
- itch.io
- Game Jolt, Newgrounds, GamePix, CrazyGames
- GOG, once the application is accepted
- Google Cloud (GCP) project hosting the online multiplayer servers

The email also asks them to give the owner full admin (owner role) on the Globulation2 GitHub org. On 2026-12-10 the owner's role there was `member`. The org's members were genixpro, Giszmo, kylelutze and stephanemagnenat. The `powerdevs` team had Giszmo, stephanemagnenat and genixpro; Kyle was not on it.

The email did not cover Steam, Flathub, F-Droid or the social accounts (YouTube, Twitch).

## Nudge sent — 2026-12-23

No replies had arrived by 2026-12-23 (Gmail, excluding spam, and the public glob2-devel archive), and the owner's GitHub org role was still `member`. On the owner's instruction, a short nudge went out on the same thread, to glob2-devel with the same three people CC'd. It asks whether they would be backup admin on even one or two accounts, and whether an org owner could make genixpro an owner. Gmail message ID `1a2a39d8b32a9b0d`.

Correction to the entry above: Gmail shows the 2026-12-10 email was sent from the bradley.allen.arsenault address, and it appears in the public list archive, so it was not held for moderation.

## Invite addresses requested from Kyle — 2026-12-23

On the owner's instruction, a private reply asked Kyle which address to use for each platform's invite and to have two-factor authentication on. It said Google Play, Microsoft, Epic and Apple would come first and the rest later. No invites have been sent. Gmail message ID `1a2a5ae5e6f9d678`.

## First access for Kyle — 2026-12-24

The owner asked in chat to invite Kyle's known contact address "everywhere we can", and said Kyle can choose another one later.

- **Google Play Console:** invite sent; a fresh load of Users and permissions shows "Invite sent". Access covers only Globulation 2 (`org.globulation2.glob2`): view app information and quality, release to production and testing tracks, manage testers, store presence, reply to reviews, policy declarations and deep links. Not granted: account admin, app admin (which can invite others), financial data, orders, draft apps, any account-wide permission.
- **Google Cloud, project `globulation2`:** `roles/viewer` (read-only) added and read back from the IAM policy. No owner, billing or deploy rights.
- **Microsoft Partner Center:** not invited. User management requires the owner to sign in with a Microsoft Entra ID account.
- **Epic, Apple, Amazon, Snap Store, itch.io, Game Jolt, Newgrounds, GamePix, CrazyGames:** not invited. None was signed in in the built-in browser. Which of them allow a second user has not been checked.

## Remaining consoles, in the owner's Chrome — 2026-12-24

The owner approved using their Chrome for the remaining invites. This updates the entry above.

- **Epic Developer Portal:** invited with the role Store Self-Publishing, limited to the product Globulation 2. Listed under Pending Invites; expires 2026-12-31.
- **Amazon Appstore:** invited with the role Developer (can submit and change app files; no payments, user management or listing text). Status Pending. The account holds only Globulation 2.
- **Snap Store:** invited as collaborator on the `globulation2` snap; "Invites successfully sent to all recipients". Snap has no narrower role on that page. The page on snapcraft.io was blank, so this used dashboard.snapcraft.io.
- **itch.io, Game Jolt, Newgrounds:** not invited; each needs Kyle's username on that site. An itch.io admin gets full access to the game, including editing its admins. Game Jolt's Full Collaborator can change everything but not add collaborators.
- **GamePix, CrazyGames:** no option to add a second user was found on the account or profile pages.
- **Apple App Store Connect:** not signed in, so not invited.
- **Microsoft Partner Center:** the Tenants page lists no associated Microsoft Entra tenant, and user management requires one. The owner would have to create or associate one.

## Kyle told about the invites — 2026-12-24

On the owner's instruction, a private email told Kyle which invites to expect (Google Play, Epic, Amazon, Snap Store), that Epic's expires 2026-12-31, and that Google Cloud view access is active. It offered to switch addresses and asked for Kyle's itch.io, Game Jolt and Newgrounds usernames. Gmail message ID `1a2a8bff1a67f0ae`.

## Apple App Store Connect invite — 2026-12-24

After the owner signed in, Kyle was invited with the roles Developer and Marketing, limited to Globulation 2 (the only app). App Store Connect confirmed the invitation was sent. These roles can upload builds and edit the listing, but cannot submit app versions for review, manage users or see finance. App Manager can submit versions but also includes "Manage users and roles", so it was not used; the owner can raise the role later. The first email to Kyle did not mention this invite, so a short follow-up on the same thread did (Gmail message ID `1a2a8ff6c4d15e02`).

## Check-in — 2026-12-25

Read only. Google Play lists Kyle as Active, so that invite was accepted. Epic, Amazon and Snap Store still show Kyle's invites as pending; Epic's expires 2026-12-31. App Store Connect was signed out, so Apple was not checked. No reply in the custody email thread since the invites, and nothing from Stéphane or Leo. The owner's GitHub organization role is still `member`.

## Stéphane agreed; GitHub ownership granted — 2026-12-25

Stéphane replied on the public list: willing to be a backup admin, and has made the owner an owner of the Globulation2 GitHub organization. GitHub's API confirms role `admin`, state `active`. Stéphane also asked for a news item and links to the new web version and binaries on the globulation2.org wiki. Checked the same day: Download and Install already links v0.11.9.8, glob2.online and the browser game; the English Main Page has none of those links. The reply also raised a concern that the pace of AI-implemented work is hard for the community to follow; the owner has not answered yet. Epic, Amazon, Snap and Apple were not rechecked in this pass because the browser was disconnected.

## Reply to Stéphane; wiki admin requested — 2026-12-25

On the owner's instruction, a reply went to Stéphane on the same thread, with glob2-devel, Leo and Kyle CC'd. It answers the concern about pace (an unusual, one-off period of intense work by the owner, not only AI), asks for the wiki account Genixpro to be made an administrator on globulation2.org, and asks which address to use for store invites, off-list. The Main Page is locked to administrators, so the news and links wait on this. Planned after that: a deeper cleanup of old pages, and automation for release news and download links. Gmail message ID `1a2afdcc56b37f8e`.

## Status

| Person | Platform custody | GitHub owner role for Bradley | Invite email |
| --- | --- | --- | --- |
| Stéphane Magnenat | Agreed 2026-12-25. No platform invites sent yet. Wiki admin for Genixpro requested 2026-12-25 | Granted 2026-12-25 | Asked 2026-12-25 |
| Leo Wandersleb | Awaiting reply | Awaiting reply | — |
| Kyle Lutze | Agreed 2026-12-23. **Accepted:** Google Play (seen Active 2026-12-25). **Invited 2026-12-24, not yet accepted:** Epic (expires 2026-12-31), Amazon, Snap Store, Apple (not rechecked 2026-12-25). **Active:** Google Cloud Viewer. **Open:** Microsoft, itch.io, Game Jolt, Newgrounds, GamePix, CrazyGames | "That's up to Stéphane" | Using the known contact address unless Kyle gives another |

Do not write the invite addresses into this public repository. Record only which accounts each person has been invited to and has accepted.
