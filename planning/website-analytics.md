# Website analytics setup and measurement

[Planning index](README.md) · [Task ledger](tasks.md) · [Product measurement inventory](../facts/product.md#measurement-and-account-infrastructure)

## Authorization and question — 2026-11-20

The user asked whether traffic to `https://glob2.online/`, particularly unique visitors, had increased after a boosted LinkedIn post, then authorized setting up analytics. This authorizes the website measurement setup recorded here; it does not establish a historical visitor baseline, marketing lift or player conversion.

The supplied LinkedIn screenshot showed **12,073 impressions**, **10,002 members reached**, and **98% out-of-network impressions** for a post shown as one day old. These are platform exposure figures, not measured visits to Glob2. No website referral totals or LinkedIn click totals were supplied with that evidence.

## Account configuration verified — 2026-11-20

The coordinating agent created a Google Analytics 4 property and web stream for `https://glob2.online/` and verified the following saved settings in the authenticated console. Private account identifiers and screenshots are omitted from this public record.

| Setting | Verified saved state |
| --- | --- |
| Public website measurement ID | `G-C1ZQ1XR0J1` |
| Reporting timezone / currency | Toronto / CAD |
| Enhanced measurement | Off |
| Event/user data retention | Two months |
| Reset retention on new activity | Off |
| Google signals | Off |
| User-provided data collection | Off |
| Granular location/device collection | Off |
| Advertising personalization | Disabled in all 307 listed regions |

The Events console subsequently showed `play_click`, `download_click` and `store_click` enabled as key events, each created for code-emitted events, with no default monetary value and **once-per-session** key-event counting. This setting deduplicates each key-event conversion count within a session; it does not suppress raw click event counts. A fresh server reload also confirmed exactly one custom-dimension row: **Destination**, event scope, event parameter `destination`. These are saved reporting definitions, not evidence that any production events have arrived.

The Reports snapshot was saved using the **User behavior** template. Saved account/report configuration is distinct from production collection and provider processing; subsequent execution states are recorded below.

## Source review and production publication

Website [PR #76](https://github.com/Globulation2/glob2-online-website/pull/76) merged as `f5b047885ba5b68f63e40e0621e23c0a4583bdf3`. Its completed verification included **50 Node tests, 29 Python tests and 421 browser passes with two intentional skips across three engines**. Independent content/design review covered two rendered rounds at 360px and 1440px, including the actual light and Night themes. An initial dark-theme capture gap was corrected before review completion. Consent copy, equal Allow/Reject actions, mobile wrapping and desktop placement passed that bounded visual review.

The reviewed implementation emits `page_view`, `play_click`, `store_click` and `download_click` only after permission on the canonical production hostname. The footer provides Analytics settings to change that choice. Campaign labels are restricted; arbitrary query strings/fragments are excluded and referrers are reduced to origins. Enhanced measurement remains disabled. Source and operational details are maintained in the website's [analytics documentation](https://github.com/Globulation2/glob2-online-website/blob/f5b047885ba5b68f63e40e0621e23c0a4583bdf3/docs/analytics.md).

The separate game-source privacy update, [PR #1880](https://github.com/Globulation2/glob2/pull/1880), merged as `0900dd137871bded2132994714e5b3e2cc6cac63` after its required checks. This source merge is not evidence of a separate game/application deployment.

The website's [production run 44865751626](https://github.com/Globulation2/glob2-online-website/actions/runs/44865751626) completed successfully for exact source `f5b047885ba5b68f63e40e0621e23c0a4583bdf3`, with verification and publication passing, including immutable preview smoke and promotion. The production receipt identifies **Hosting version `473a3ce9b17b83e3`**, release `1795235753601000`, released **2026-11-21 at 04:35:53.601 UTC / November 20 at 23:35:53.601 Toronto**. The source worker independently read back that server release time through the Firebase API.

## Live collection verification — 2026-11-20 at 23:36 Toronto

A fresh canonical-site browser emitted **zero Google requests before opt-in**. After allowing analytics, Google's collection endpoint returned **HTTP 204** for exactly one `page_view` and each of the three exercised intent events: `store_click` (`microsoft`), `play_click` (`browser`) and `download_click` (`installer`), all addressed to `G-C1ZQ1XR0J1`. These requests occurred at **2026-11-21 04:36:56.913–04:36:57.075 UTC**, or November 20 at **23:36 Toronto**. The test used internal/QA campaign labels and `analytics_verification`; these are operator validation traffic, not acquired-player evidence.

The live check also confirmed host-only 90-day analytics cookies, zero Content Security Policy errors, and withdrawal through Reject analytics clearing the cookies and reloading. The source worker retained the detailed receipt in the website's ignored `artifacts/analytics/live-receipt.json`; raw client identifiers and browser artifacts are excluded from this public repository.

An independent Firefox visit then allowed analytics and clicked the Microsoft store link at approximately **2026-11-21 04:38 UTC / November 20 at 23:38 Toronto**, using the internal/QA `analytics_verification` campaign and `firefoxcheck` label. The reviewer verified processed GA4 Realtime output: **one active user** in both the last-30-minute and last-five-minute views, **Downloads — one page view**, and event counts `first_visit` 1, `page_view` 1, `session_start` 1 and `store_click` 1. The `store_click` key-event count was also **one**. This is controlled operator traffic, not a LinkedIn visitor or genuine acquisition result.

**Website analytics setup and provider-processed collection are verified.** The initial automated three-click batch was not visible in the reviewed Realtime output, so `play_click` and `download_click` remain verified as accepted HTTP 204 requests only, rather than provider-processed report entries. Ordinary acquisition/engagement reports and a meaningful comparison baseline require subsequent traffic and processing; no visitor-growth or campaign-lift conclusion is established.

## Measurement goals and interpretation

- Establish dated website visitor and page-view totals after verified collection begins, using the configured Toronto reporting timezone and equivalent comparison periods. Record the exact visitor metric shown by GA4. The implementation is opt-in: users represent consenting browsers, with Do Not Track and Global Privacy Control excluded, rather than all visitors or a census of individual people. Shared devices, cookie deletion and script blocking further affect counts.
- Inspect acquisition source/medium and campaign data where actually received. A traffic change after a post is temporal association; attributing that change to LinkedIn requires supporting referral/campaign evidence and still does not establish causation.
- Keep website visits, outbound Play/store clicks, game account activity, installations and actual gameplay distinct. Do not claim outbound-click measurement until the implemented events and saved reports are verified.
- Preserve the collection-start boundary. A newly installed tag does not reconstruct earlier website visits. An incomplete first day is not comparable with a full previous day, and a fresh property has no prior-period site baseline.
- Identify operator verification traffic separately when interpreting launch figures. A successful test visit or click establishes a technical path, not an acquired player or campaign result.

## Existing evidence and limits

The earlier website inventory reported no identified public-site analytics or measured acquisition funnel. It was a bounded source review, not a comprehensive audit of private accounts. See the [historical product inventory](../facts/product.md#measurement-and-account-infrastructure).

A Search Console domain property for `glob2.online` was verified on **2026-10-31** for OAuth branding, as recorded in the [domain operations ledger](domain-migration-operations.md#google-branding-and-ownership-follow-up--2026-10-31). Search Console search-performance figures concern Google search exposure/clicks; no export or website traffic trend has been recorded here.

Game administration reporting is a separate source-defined system for authenticated guest/registered account-day activity, with anonymous visitors excluded. Its implementation does not establish current live player totals or website visitor counts.

## Completed setup and subsequent measurement

MKT-063 is complete for the authorized setup: account/report configuration is saved, reviewed source is published, opt-in behavior and live collection are checked, and an independent controlled visit is visible in processed Realtime output.

Subsequent measurement should record ordinary report availability, genuine traffic periods and any collection/access limitations, keeping operator checks separate. Compare complete periods only after data exists; preserve any earlier server/platform evidence separately if subsequently found. Processed `play_click`/`download_click` report entries were not observed in this bounded verification and remain a reporting follow-up, not a claimed result.

## Acquisition read — 2026-12-24

Read only, in the owner's signed-in Chrome session (GA4 property "Glob2 — glob2.online", Traffic acquisition, 2026-09-24 to 2026-12-22; collection began about 2026-11-21 and counts only visitors who allow analytics). **74 sessions** in total: globulation2.org referral 32, direct 21, github.com 9, the owner's personal site 4, chatgpt.com 3, reddit.com 2, Google organic search 1, not set 1, internal QA 1. **No session came from itch.io, Game Jolt, GamePix, Newgrounds, Epic or any other store or portal.** Limits: opt-in collection undercounts; GamePix and the ad portals strip external links by policy; app stores usually pass no referrer. So this shows no measurable inbound from portals, not proof of none.

## Traffic outside the consent prompt — 2026-12-24

Question from the owner: how much traffic does not accept analytics, and what is known about it. Read only.

- **No request-level record exists.** The site is on Firebase Hosting, and its Cloud Logging link is off: the hosting project holds no `firebase_domain` request logs. The site sends nothing to GA4 before consent, and it does not count declines. So visits, pages, referrers and countries of non-consenting visitors are unknown.
- **Bytes served (Cloud Monitoring, `firebasehosting.googleapis.com/network/sent_bytes_count`, domain glob2.online):** 53.3 GB from 2026-11-02 to 2026-12-24. Typical day 100–400 MB. A burst from 2026-12-05 to 2026-12-15 served about 43 GB (15.5 GB on 12-11, 8.3 GB on 12-13, 5.8 GB on 12-10); cause unknown without logs. The built site is 143 MB, so the peak day equals about 108 full copies. Bytes include crawlers, the site monitor (every 15 minutes) and deploy smoke tests, so they cannot be turned into a visitor count.
- **GitHub release downloads (all sources, not only the website):** v0.11.9.3 (2026-11-29) 376; v0.11.9.6 (2026-12-10) 634, of which Windows setup 216 and Windows ZIP 254; v0.11.9.7 (2026-12-23) 48 on its first day. These include release pipelines, package bots and mirrors.
- **Compare:** GA4 recorded 74 consenting sessions in about a month.

Next step if wanted (owner decision, not done): link Firebase Hosting to Cloud Logging, which records every request (path, referrer, user agent, country) without cookies; the privacy policy would need a matching line.

## Request logging turned on — 2026-12-24

**Approval:** after reviewing what the logs contain, the owner said "Turn it on". **Done (about 01:10 UTC, Firebase console, owner's signed-in Chrome session):** linked the Cloud Logging integration on the hosting project and set Hosting to export **1 of 5 sites**, `glob2-website-personal-20261027` (glob2.online, glob2online.com and the web.app domain). The project's four unrelated sites were deselected; App Hosting and Crashlytics have nothing to export. The console's setup step states that exported data falls under the Cloud Logging terms.

- **What is recorded per request:** full URL, status, response size, cache hit, referrer, user agent, client IP, and `remoteIpCountry` / `remoteIpCity`. No cookies; applies to every visitor.
- **Limits:** 30-day retention by default; 50 GiB of log processing per month at no cost; entries can be delayed or occasionally dropped; no built-in sessions or unique visitors.
- **Query:** `gcloud logging read 'resource.type="firebase_domain"' --project <hosting project>`.
- **Open:** the privacy policy says hosting providers "may process" IP addresses and browser headers, but not that we keep request logs. A line was drafted for `docs/mobile/privacy-policy.md` in the game repository (the website copy is synced from it); opened as [glob2#2059](https://github.com/Globulation2/glob2/pull/2059) on the owner's "Open the PR" (2026-12-24). Merged as `e18b2a38df` on the owner's "Merge and sync". Website sync [glob2-online-website#103](https://github.com/Globulation2/glob2-online-website/pull/103) merged as `2d8e44cc98` after one rerun of a flaky WebKit video test; deploy run 51490027074 succeeded, and https://glob2.online/privacy/ shows the new paragraph and "Last updated: 23 December 2026".
- **Verified collecting:** first entries arrived about 01:30 UTC on 2026-12-24, with country and referrer populated.

**Moved 2026-12-24:** the website now serves from site `globulation2` in the dedicated project, and request logging was linked there the same day (Hosting, 1 of 1 sites). Query with `--project globulation2`. There is a gap of roughly 40 minutes (about 15:20–16:00 UTC) between the domain move and the new link; earlier entries remain in the old project for 30 days.
