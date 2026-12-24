# Domain migration operations handoff

[Migration ledger](domain-migration.md) · [Planning index](README.md)

Initial migration observed and changed on **2026-10-30**; browser metadata and
domain-ownership follow-up observed on **2026-10-31**, and final branding closure
verified on **2026-11-01**. This record describes the live application
transition, completed website/qualified frontend deployment and completed
branding publication; it is not evidence of a new game release. All deployment operations targeted personal project
`bradley-personal-20261027`. Existing buckets whose names contain `pharaoh-418820`
were retained. The former domain registration was not changed.

## Application state and restart safety

The existing `glob2-staging` VM in `northamerica-northeast2-a` serves both
`app.glob2.online` and `app.glob2online.com`. Its canonical origin and advertised
realtime endpoint use the new hostname. During the initial canonical-domain
transition, the API, relay and edge retained their existing image references;
no image build, image pull or game release was run for that transition.
API and relay health checks passed. Active matches were checked immediately before
service transitions and were zero. The aggregate account count was 307 before and
after. Existing database, signing-key, certificate and other persistent volumes
were retained.

Runtime configuration remains in `/opt/glob2/config/production.env` and
`/opt/glob2/config/instance.yaml`; Compose is
`/opt/glob2/src/deploy/compose.yaml`. Private backups are retained beside the
changed configuration files. Do not publish their contents.

The persisted environment selects `app.glob2.online` as `GLOB2_DOMAIN`,
`https://app.glob2.online` as `GLOB2_PUBLIC_ORIGIN`, and the former application
hostname as `GLOB2_ADDITIONAL_DOMAIN` and `GLOB2_AUTH_REDIRECT_DOMAIN`.
`instance.web.allowedOrigins` and `GLOB2_RELAY_ALLOWED_ORIGINS` include both
application HTTPS origins. The relay list is comma-separated. The live Compose
file includes the corresponding relay override and edge environment fields.

Initially the old edge image embedded its prior Caddy configuration. A graceful
reload alone would not persist the migrated configuration across a container
restart. After
checking for active matches, the edge was recreated with its existing image,
certificate volumes and a temporary read-only configuration mount:

```text
/opt/glob2/config/domain-migration.Caddyfile:/etc/caddy/Caddyfile:ro
```

The file starts with the existing image configuration and adds only the migration
sign-in matcher. The final container environment and mount were inspected after
recreation. A missing scoped `GLOB2_PUBLIC_ORIGIN` entry was corrected with a
second short edge recreation; the correction retained image digest
`sha256:f1aaadea67d60630cab9a664f30b051975b0d6d2fe2d73535926d6949f1e82f0`.
The API, relay and database were not restarted for those edge corrections.

### Temporary edge bridge retired

The successful qualified frontend rollout below **removed** the temporary
`/etc/caddy/Caddyfile` bind. The current image bakes the reviewed migration
configuration. Certificate volumes, the read-only `/srv/play` bind, both domain
allowlists and canonical-origin settings remain in place. The old bridge file and
private rollback snapshot are retained only for rollback; they no longer override
the running image.

For a future rollback, restore the prior image and bridge bind together while
preserving the public bridge's original ownership and **0644** mode. Private
backups and environment files remain private; never transfer a backup's **0600**
mode onto a public runtime configuration file. Avoid blanket checkout/reset/clean
operations on the VM's deliberately modified deployment checkout. Recheck active
matches, both hosts, sign-in, recovery paths and realtime after any separately
reviewed edge transition.

## Frontend activation incident and recovery

The first narrow frontend activation attempt failed its immediate TLS startup
probe. That initial result remains inconclusive: it does not establish a
candidate regression or a successful rollout. At the recovery point described
below, the candidate had been rolled back and was not deployed. The later
successful rollout is recorded separately; it does not change this incident.

The automatic rollback introduced a separate operator error. It restored the
private backup's **0600** mode onto the non-secret public Caddy bridge rather
than restoring the public file's original metadata. The old non-root Caddy then
could not read its configuration, logged permission denied and restarted in a
loop. This caused a real application-access outage; no duration is inferred
from the available observations.

Recovery restored the exact reviewed public bridge and old image digest
`sha256:f1aaadea67d60630cab9a664f30b051975b0d6d2fe2d73535926d6949f1e82f0`,
setting **only that non-secret public bridge** back to **0644**. Both application
hosts independently passed TLS and `/api/v1/instance` **200** with the new
canonical origin at **22:08:37 America/Toronto on 2026-10-30 / 02:08:37 UTC on
2026-10-31**. These are recovery checks, not candidate acceptance or a completed
multiplayer match.

Private environment/instance files and backup contents/permissions remained
unchanged. API, relay and database were not recreated during the activation
attempt or recovery. The independently verified website deployment, live
`220b965` identity and complete former-website redirects remain separate,
unchanged outcomes.

Before retrying, the operator corrected original-metadata restoration and bounded
readiness, added emergency-recovery and detached-job guards, and passed eight
operational guard tests. The actual production UID/GID **10001:10001** audit read
and hashed all 513 public files; static files and the Caddyfile were **0644**, nine
public directories were **0755**, and an isolated hardened start served both hosts
over local-CA TLS. That isolated audit did not reproduce or explain the first
production failure. The failed candidate container was removed before startup
diagnostics were retained, so the original startup cause remains inconclusive.
Preserve the failed activation and rollback/recovery evidence.

## Completed qualified frontend rollout

The separately approved detached one-shot
`frontend-domain-20261031T022941Z-49f8dd0c` completed with exit **0** at
**22:35:37.366 America/Toronto on 2026-10-30 / 02:35:37.366 UTC on 2026-10-31**.
The active-match gate was **zero**. The final live loaded OCI image is:

```text
sha256:c44335a7ef05555fc3f1c0990e6d7e339eda7dac971b6ca14f41014fd314bef6
```

Its configuration ID is
`sha256:0361b88e8110e892793c72affb93f228ead1acbc3f60024be84aa86e2e354d74`.
Provenance is frontend mirror source `86d13e76f71587f4ce8dedb9e0ff61b4a9a3fec3`,
reviewed public edge source `d01722f63167ebc1133de15360a4a9f46b292b62`, and design
`220b965b061e402df7531fa0f9ad5104bf29a638`. All 513 frontend file hashes and all
190 existing game-file hashes matched the reviewed manifests. API, relay and
Postgres retained the same container identities, images and mounts. No game build,
game release, API/relay recreation or database change occurred in this rollout.

The strict bounded readiness check passed on both application hosts at **22:35:30
Toronto / 02:35:30 UTC**. It waited through one observed SSL startup transient
without weakening TLS verification or triggering a premature rollback. That later
transient does not prove the cause of the earlier inconclusive startup failure.
The temporary Caddy bridge bind was removed because the reviewed configuration is
baked into the new image. The bridge file remains only as rollback material.

Public live checks at **22:37:43 Toronto / 02:37:43 UTC** passed all **nine checks
in each of Chromium and WebKit**: new About/download links, fallback-to-cookie
migration, actual website/application and API-sign-in theme sharing, exact
bootstrap GET/HEAD on both hosts, revalidation, case-sensitive routing, explicit
cookie priority and old/new cookie isolation. Eight public TLS/API/play/mobile
association routes returned **200**; all four former/new host and Origin
WebSocket combinations and a relay-upgrade probe returned **101**. All 64 old
hashed asset URLs retained their exact bytes. The full live monitor passed. Independent
readback verified both public design manifests identify `220b965` and the
exact API-page bootstrap/cache behavior.

Qualification also passed 294 web unit tests. The broader adjusted frontend suite
was **41 passed, five failed, four skipped**. Fresh equivalent baseline/candidate
comparisons reproduced the same four failures and passed the fifth flaky case on
both; no candidate-only failure appeared. Preserve these limits rather than
calling the entire suite green. No multiplayer match was completed, and no live
Firefox browser test body ran.

## Verified application behavior

- New-host TLS is valid. Both instance endpoints advertise
  `https://app.glob2.online` and `wss://app.glob2.online/realtime`.
- Existing-account Google sign-in completed through the new callback and returned
  to the application. Both former and new OAuth origins/callbacks remain
  configured; the existing personal-project OAuth client and secrets were retained.
- Old-host GET `/signin` and `/auth/*/start` return **302** to the new host,
  preserving the path and encoded query. This begins the OAuth state cookie on
  the same origin that receives its callback. Callbacks and POSTs are excluded
  from this narrow redirect.
- Old-host `/play/`, `/api/v1/instance` and association files remain **200**.
  Both browser-game hosts retain the isolation headers. WebSocket upgrades were
  **101** for all four combinations of former/new host and browser Origin.
- The tests above did not complete a multiplayer match. Existing browser saves
  remain origin-bound; they are not automatically copied between domains.
  Browser cookies also do not transfer between the two domain families. Native
  access tokens may need refresh after the issuer change; opaque refresh and
  device credentials remain backed by the same database. Retain the former
  application recovery and API endpoints during qualification of shipped clients.

The deployed frontend now uses the new website/download destinations and design
`220b965`. Website/application/API-page theme sharing and fallback migration are
verified above. Former application API/recovery endpoints and old hashed asset
URLs intentionally remain for shipped-client and open-tab compatibility.

## Feeds, variables and monitoring

The public feed bucket retained its existing name and URLs. Its CORS configuration
now allows new apex/WWW origins alongside all prior origins. A request for the
rankings object returned **200** and
`Access-Control-Allow-Origin: https://glob2.online`.

The website repository variable `API_ORIGIN` now selects the new application
origin. The release-mirror variable `GLOB2_ONLINE_WEBSITE` selects the new website.
Readback confirmed both values. Updating them did not dispatch a release.

Cloud Monitoring does not permit changing an uptime check's monitored resource.
A replacement application check, `glob2-multiplayer-app-B2WF84Y7Drw`, targets
`app.glob2.online` with the previous HTTPS, certificate validation, API path,
five-minute interval and USA probe settings. The existing application availability
policy now follows that check. The former check,
`glob2-multiplayer-app-rI7tosdUrOI`, remains as **Glob2 app legacy compatibility**.
After both new website names passed HTTPS, replacement website check
`glob2-public-website-0-k989RRMuM` was created for `glob2.online`; existing policy
`824494495873556283` was retargeted with the same settings. The former website
check remains as **Glob2 website legacy compatibility**. Notification recipients
were not changed.

## Website HTTPS and deployment transition

Cloud DNS delegation and the new apex/WWW/application records are published.
Firebase custom domains for `glob2.online` and `www.glob2.online` exist on the
existing website site. Newly requested ACME TXT records were added to the personal
Cloud DNS zone. Earlier checks rejected the website certificates while Firebase
retained obsolete registrar parking answers in its discovery cache.

At **20:25 America/Toronto on 2026-10-30 / 00:25 UTC on 2026-10-31**, both new
website names returned HTTPS **200** with valid hostname certificates. Firebase
reported `HOST_ACTIVE` and `OWNERSHIP_ACTIVE`, with `CERT_PROPAGATING` / `TEMPORARY`
and no issues. This establishes observed HTTPS readiness; managed-certificate
propagation is still in progress.

[Website PR #57](https://github.com/Globulation2/glob2-online-website/pull/57)
merged as `7d0d5e401c42b8d61cbec3598f489311f5409964`. The [main workflow](https://github.com/Globulation2/glob2-online-website/actions/runs/41150137135)
passed verification, including all three hosted browser projects, but its publish
preview smoke encountered stale Firebase edge redirect configuration immediately
after candidate release. The candidate API configuration was correct; the failed
workflow did not promote production.

The exact existing candidate subsequently passed the complete smoke check:
**29 handbook chapters and 237 immutable media assets**. The authorized operator
then promoted that same immutable version, `c1941eff894c0639`, as release
`1793407232643000` at **20:40:32 America/Toronto on 2026-10-30 / 00:40:32 UTC on
2026-10-31**. No rebuild or asset substitution occurred. The previous production
version is `8b593ba5415e69f4`; preserve it as the rollback reference.

The full live `https://glob2.online` smoke check passed after promotion. Home,
downloads, privacy, terms and learn routes returned **200** with new-domain
canonicals and no former-domain player links. Robots and sitemap use the new
hostname; the theme metadata identifies `e826954`; the feed returned **200** with
the new-origin CORS header. The original workflow publish failure remains
historical evidence alongside this separate successful operator promotion.

Around **20:42 Toronto**, the former apex/WWW domains and new WWW received
`redirectTarget=glob2.online`. Both WWW hosts initially passed **301** checks while the former apex still returned
stale **200** responses. The apex converged naturally. At **20:44 Toronto on
2026-10-30 / 00:44 UTC on 2026-10-31**, all **12** HTTP/HTTPS root/deep-path cases
for the former apex/WWW and new WWW returned **301** to `https://glob2.online`,
preserving encoded queries exactly. Followed privacy routes on all three
redirecting hosts reached the new **200** page. Firebase operations completed
without errors, with active host/ownership/certificate states and no legacy-domain
conflict. Former-domain certificates remain valid. The full live availability
monitor passed.

## Subsequent source integration

Website [PR #58](https://github.com/Globulation2/glob2-online-website/pull/58)
merged as `651401b4130e4ccdf83d0712e931681f777f305f` after final hosted verification
passed. It combines durable operations guidance, bounded Hosting convergence
checks and the `220b965` theme-preservation baseline. The [new main workflow](https://github.com/Globulation2/glob2-online-website/actions/runs/41153025573)
completed successfully for this source, with both verification and publication
jobs passing. Independent `https://glob2.online/design-system.json` readback
confirms `220b965b061e402df7531fa0f9ad5104bf29a638`. The run’s downloaded Hosting artifact records candidate and promoted version
`2c873c3132936a9a`, production release `1793408963340000` and previous version
`c1941eff894c0639`, with `unchanged=false`. The earlier `e826954` release remains
historical evidence and a rollback reference, not the current theme.

Public game [PR #1286](https://github.com/Globulation2/glob2/pull/1286) merged as
`9c49bfb1c52a5f6a8f06a78950838a76980e0de2`. The release mirror normally merged
its existing baseline and that reviewed upstream history as
`fc90352cfcfa622e450121e094d4c6c43572b472` (parents `86d13e76` and `9c49bfb1`).
The exact final tree matches the reviewed upstream; there was no force push,
history rewrite or automatic deployment. The subsequent routing-source merge is
`68f7fc038c3d758daf67a69ed9bf65f11e2e08a2` (parents `fc90352` and `3ca77178`),
with exact tree matching reviewed upstream `3ca77178`; existing tags and history
were preserved.

The API-page bootstrap and asset-namespace CSP preservation follow-up is published
in [PR #1287](https://github.com/Globulation2/glob2/pull/1287), source `d01722f631`,
merged as `3ca77178`. Focused real-Caddy cases passed. Candidate qualification is
complete with explicit baseline-known failures retained by the implementation
work unit. The first narrow Caddy activation was rolled back, with the incident preserved
above. Following reviewed readiness, metadata restoration and non-root permission
checks, the qualified frontend is now live as separately verified in the completed
rollout record. All related source PRs #58, #1286 and #1287 are merged and mirrored;
no further source changes are required for the remaining browser-only handoff.

## Google branding and ownership follow-up — 2026-10-31

The OAuth branding home, privacy and terms fields were saved as
`https://glob2.online/`, `https://glob2.online/privacy/` and
`https://glob2.online/terms/`. A fresh reload verified persistence, and all three
URLs independently returned HTTPS **200**.

The initial branding verification attempt required Search Console domain
ownership. A domain property for `glob2.online` was added, and one public Google
verification TXT record was appended to the personal Cloud DNS zone with TTL
**300**. The original Firebase hosting TXT value was preserved. All four
`ns-cloud-a1` through `ns-cloud-a4` authoritative nameservers returned both values,
with no regression to the existing RRset. Search Console confirmed ownership via
**Domain name provider** at **07:34 America/Toronto / 11:34 UTC on 2026-10-31**.
No verification token value is reproduced in this public record.

**Historical verification gap on 2026-10-31:** the branding check required waiting
at least **24 hours** after ownership verification before retrying. That minimum
elapsed at **2026-11-01 11:34 UTC / 06:34 Toronto** after the overnight clock
change. At that earlier stage, saved branding fields and verified Search Console
ownership did not establish branding verification. The verification issue and
wait evidence remain preserved; the successful later result follows below.

Screenshots remain outside Git in the game worktree's ignored
`artifacts/domain-migration/branding/`: `saved-branding-links.png`,
`ownership-verified.png` and `verification-issue.png`. Chrome control was released
back to the separate publishing chat. No account permission changes were made.

## Google branding verified and published — 2026-11-01

After the ownership-propagation interval, the **I have fixed issues** retry passed.
Google then offered **Publish branding**, which was applied. At approximately
**07:29 America/Toronto / 12:29 UTC on 2026-11-01**, the final console state said:

> Your branding has been verified and is being shown to users.

A fresh reload independently confirmed that exact state and the three correct
saved URLs. All three public URLs returned HTTPS **200** again, and both the
Google verification and original hosting TXT values resolved. The ignored
screenshot `artifacts/domain-migration/branding/published-branding-20261101.png`
records the final state alongside the earlier saved-link, ownership and
verification-issue evidence. No authenticated console screenshot is committed.

The final branding step changed no OAuth client, origins, secret, runtime,
permissions, storefront or mirror configuration. Chrome was explicitly released.
The newer `finish-google-branding-verification` timer was **deleted after
successful completion**, separately from the earlier migration automation's
already recorded deletion.

## Apple service field and retained legacy homepage — 2026-10-31

The separately coordinated publishing work saved the optional Apple **User Privacy
Choices URL** as `https://app.glob2.online/account` and verified the persisted
value by fresh reload. This is the optional account/service endpoint, **not the
Privacy Policy URL**. The actual Privacy Policy URL remains the existing GitHub
`docs/mobile/privacy-policy.md` destination; privacy-data answers were preserved.
The earlier session-expiry/reauthentication gap is no longer outstanding. Follow
the [storefront ledger](approved-storefront-rollout.md#destination-status) for its
separate release/submission states.

The user clarified that the migration changes `glob2online.com` references and
leaves the game repository's `globulation2.org` About homepage alone. That legacy
homepage is deliberately unchanged. GitHub sign-in or About-editor capability is
therefore no longer a migration prerequisite. The website repository About field
was already changed from the former modern domain to `https://glob2.online/`.

## Verification evidence and remaining operations

Sanitized operational outcomes are recorded above. Detailed local evidence is in
the website checkout's ignored `artifacts/domain-migration/`: `promotion.json`,
`candidate-smoke.log`, `live-smoke.log`, `live-site-checks.json`,
`domain-redirect-updates.json`, `domain-redirect-state.json`,
`domain-redirect-checks.json` and `live-monitor.log`. The subsequent automatic
website release artifacts are in `website-651401b-release/` (`release.json` and
`promotion.json`), downloaded from the successful main run. These local artifacts are
operator evidence, not public repository files; preserve private configuration
and credential material outside Git. The sanitized final application rollout
summary is `frontend-candidate/live-rollout/final-rollout-evidence.json` in the
game worktree's ignored domain-migration artifacts, alongside `REVIEW.md`,
`candidate-image-manifest.json` and `permission-start-audit.json`. Its supporting
`approved-job-result.json`, `live-browser-results.json` and `live-http-checks.json`
record the activation and public checks. Website evidence also includes
`post-frontend-live-monitor.log`.

The recorded migration is **complete as of 2026-11-01**. Website deployment,
the full website redirect matrix, qualified application frontend, Apple service
field replacement, and final Google branding verification/publication are all
verified above. There is no remaining active migration gate or user-action
handoff.

The game repository's legacy `globulation2.org` About homepage remains deliberately
unchanged under the user's clarified scope. Historical source/capture URLs and
former application API, browser recovery and old hashed asset endpoints remain
intentionally available; these are compatibility/provenance records, not unfinished
website redirects. Keep former-domain registrations, DNS and certificates
maintained for inbound links and shipped-client recovery.

The earlier `finish-glob2-domain-migration` automation was deleted when its
stop-on-user-action condition was reached. A later
`finish-google-branding-verification` timer handled the final recheck and was
also deleted after success. No follow-up schedule was recreated or remains
active. Chrome was released after the completed work.

## Former-domain renewal disabled — 2026-11-18

The user subsequently chose to cancel the `glob2online.com` registration entirely,
superseding the earlier instruction to maintain its registration indefinitely.
Live Cloud Domains inspection confirmed that this registration remains in GCP
project `pharaoh-418820`, separately from the personal-project deployments above.

Only this registration's automatic renewal was disabled. The supported
`gcloud domains registrations configure management` command completed successfully,
and a fresh server read confirmed both `preferredRenewalMethod` and
`renewalMethod` are **`RENEWAL_DISABLED`**. The registration remains **`ACTIVE`**
with expiration **`2027-10-02T02:30:43Z`**; its transfer lock remains **`LOCKED`**.
This is verified non-renewal, not immediate cancellation or deletion.

[Cloud Domains deletion rules](https://docs.cloud.google.com/domains/docs/delete-domain)
prevent deleting an active registration until it expires or transfers out. No
transfer, paid operation, DNS, hosting, nameserver, privacy, transfer-lock or other
resource change was performed. The registration entry remains until it becomes
eligible for deletion. No future expiration or deletion is claimed as completed,
and no follow-up automation was created.

## Former-domain state check — 2026-12-24

Read only, at the owner's request ("verify if glob2online.com was successfully transferred … into the new one").

- **Registration: moved to GoDaddy, not to another Google Cloud project.** Mail shows the transfer was requested on 2026-12-02, auto-approved by Squarespace (Cloud Domains' registrar) on 2026-12-08 and confirmed complete by GoDaddy the same day. WHOIS agrees: registrar GoDaddy.com, LLC, updated 2026-12-08, expiry **2028-10-02** (the transfer added a year), transfer lock on. This supersedes the 2026-11-18 entry (renewal disabled in Cloud Domains).
- **Old project `pharaoh-418820`:** `DELETE_REQUESTED`; its contents can no longer be read.
- **DNS: in the new personal hosting project.** Cloud DNS zone `glob2online-com` (created 2026-10-27) is authoritative: its name servers match the registry delegation (`ns-cloud-d1`–`d4`). Records: apex A to Firebase Hosting, `www` CNAME to the hosting site, `app` A record, hosting verification TXT records.
- **Serving:** `https://glob2online.com/` and `https://www.glob2online.com/` return 301 to `https://glob2.online/`; `https://app.glob2online.com/` returns 200.
- No Cloud Domains registration exists in any project the owner's account can list (the Cloud Domains API is not enabled in them).

## Hosting moved to a dedicated Google Cloud project — 2026-12-24

**Approval:** after a hosting cost review, the owner said "it makes sense to move it to its own project properly" and chose: no organization, project ID `globulation2`, buckets keep their names, a new Google sign-in client. For the console-only steps: "you can do the steps you need me for by opening them up in chrome".

**Cost work first (same session, old project `bradley-personal-20261027`):** registry cleanup policies set, about 90 GB of unused images and build leftovers removed from the VM, VM resized from `e2-standard-4` to `e2-standard-2`, boot disk replaced 150 GB to 80 GB, two old machine images and the old disk deleted. Source PR Globulation2/glob2#2061 makes each deploy remove unused images.

**Done in `globulation2` (project number 1001764738396):**

- Budget of 150 CAD a month with alerts. Network `glob2`, firewall rules for web and IAP SSH only, static IP `34.130.165.38`.
- VM `glob2-staging` recreated from a snapshot; all 13 containers healthy. `app.glob2.online` and `app.glob2online.com` point at the new IP. Outages during the night's cutovers: 01:56–02:00, about 02:16–02:19 and 03:33–03:38 UTC.
- Buckets `glob2-backups`, `glob2-browser` and `glob2-website-public` moved under the same names; object counts and sizes matched. Public website objects returned 403 for about a minute during the move.
- Artifact registries, service accounts, custom roles, keyless GitHub sign-in (Workload Identity Federation) pools and providers, uptime checks and alert policies recreated. The default compute account holds no role.
- Cloud DNS zones `glob2-online` and `glob2online-com` copied record for record (name servers `ns-cloud-b1`–`b4.googledomains.com`).
- GitHub settings switched: release mirror deploy, browser-release and Play environments; website repository deploy, feed and Twitch settings.
- Play Console: `glob2-play-internal@globulation2…` and `glob2-play-production@globulation2…` invited with the app-level permissions in the release guide; both show Active. The old project's two accounts are still listed.
- Source PR Globulation2/glob2#2064 and website PR Globulation2/glob2-online-website#104 merged; release mirror synced to public master `032df5d537`.
- GoDaddy: `glob2online.com` name servers changed to `ns-cloud-b1`–`b4` (submitted about 04:25 UTC; the registry still showed the old set minutes later).
- Ratings and Twitch feed jobs ran successfully against the moved bucket with the new accounts (runs 51508780350, 51508784280).
- NameCheap: `glob2.online` name servers changed to `ns-cloud-b1`–`b4` after the owner signed in (about 04:55 UTC; WHOIS shows the new set).
- New Google sign-in client created in `globulation2` after the owner agreed to Google's API Services User Data Policy ("I agree"): web client "Globulation 2 Online" with the old client's four origins and two redirect URIs, branding links to the home, privacy and terms pages, published to production. Its public client ID is stored as secret `GLOB2_GOOGLE_OAUTH_CLIENT_ID`.
- Server switched to the new sign-in client at 05:03 UTC: the owner stored the secret in Secret Manager, and `deploy/configure-signin.py` wrote it and the client ID to the server and restarted the API and worker (config backups kept beside the files). `/auth/google/start` now redirects with the new client ID and Google shows its sign-in page rather than an error; a full sign-in by a person is not yet confirmed.
- First server deploy through the new project succeeded (mirror run 51511001914, about 04:40–05:30 UTC): all image builds pushed to the new registry and the deploy step passed; the site monitor passes afterwards and the sign-in redirect still carries the new client ID.

- Website publishing fixed (owner said "Grant it temporarily", about 14:00 UTC): with Firebase Hosting Admin granted for a few minutes the deploy account could create a version; testing that role's permissions one at a time showed `firebase.clients.get` is the one required. Added to `glob2WebsitePublisher`; Hosting Admin and the probe role removed; recorded in [glob2-online-website#105](https://github.com/Globulation2/glob2-online-website/pull/105). A rerun of the failed publish is refused by design (the identity provider accepts first attempts only); the merge's own run 51606297394 published to `globulation2`.
- Website domains moved to the new site (about 15:00–15:20 UTC): added glob2.online, www.glob2.online, glob2online.com and www.glob2online.com to site `globulation2`, changed both `www` CNAMEs to `globulation2.web.app` and both `hosting-site=` TXT values to `globulation2`. All four show host, ownership and certificate active on the new site; no interruption seen; the site monitor passes. Certificates carried over, so the ACME TXT records were not touched.
- Cleanup: removed the owner's temporary impersonation right on the deploy account, deleted the empty test site `glob2-online-website`, and dropped the old web.app origin from the public bucket's cross-origin list.

- Request logging turned on for the new project (owner said "Turn it on", about 16:00 UTC, Firebase console): Cloud Logging linked, Hosting exporting 1 of 1 sites, nothing else exporting. Entries are arriving; query with `--project globulation2`. Logs from before the move stay in the old project until they expire (30 days).
- Old project cleanup (owner: "Yes, you can delete the stuff in the old project"): deleted the stopped VM and its 80 GB disk, snapshot `glob2-host-move-20261224`, static IP 34.130.160.2, the three `glob2-*` firewall rules, both alert policies and four uptime checks, the four custom domains and the Hosting site `glob2-website-personal-20261027`, and the two glob2 DNS zones. Site monitor passes afterwards. Nothing outside the glob2 names was touched.

- Old project cleanup finished (owner approved the exact command): deleted registries `glob2-online` and `glob2-online-cache` (about 44 GB), the seven `glob2-*` identity providers and the `glob2-play-production` pool, all eleven `glob2-*` service accounts, the four `glob2*` custom roles and the three `GLOB2_*` secrets. No glob2 bindings remain; the site monitor passes. Deleted service accounts can be restored for 30 days.

- Analytics reader fixed (owner: "We can add a new account or create a new account if we need to", no restore of the old one): the Analytics console refuses every service account from the new project, a brand-new one included, so the new account `glob2-ga-reader@globulation2.iam.gserviceaccount.com` was added as Viewer on property 565351683 through the Analytics Admin API (`properties.accessBindings.create` in Google's API Explorer; the owner clicked Execute and approved the Google prompt; response 200). A report run as that account returns data. The owner's account holds token-creator on it, which is how scripted reads sign in. The unused `glob2-analytics-reader@globulation2…` was deleted. The dead old-project reader row is still listed in Analytics: removing it fails with "Failed to update data", and it grants nothing since the account no longer exists.

- Final cleanup (owner: "Sign-in works, delete"): the owner confirmed a real Google sign-in through the new client, then the old sign-in client (`888234813688-o6gb…`) was deleted in the old project's console (restorable for 30 days). The two old-project accounts were already gone from Play Console's user list once their service accounts were deleted; it now lists the owner, the two `globulation2` accounts and a pending invite. The server's config backups from the client switch still hold the old, now useless, client secret.

- Server leftovers removed (owner: "clean up the 6 GB of October leftovers"): about 9 GB under `/opt/glob2` deleted, all dated October and referenced by no container, compose file or service: `test`, `test-closed`, `web-load`, four `web-client-backup-*` folders, two `admin-web-*` build folders, `ai-map-image`, `stripe-sandbox-fix`, `artifacts`, and nine old build and deploy logs. Kept: `src` (live checkout, including its build folder the deploy uses), `config`, `backups`, `deploys`, `key-archive`, `web-client`. `/opt/glob2` is now 12 GB; all containers up and the site monitor passes.

**Open:**

- Nothing outstanding for the move. Later, unrelated: the `e2-medium` decision after a week of memory data.
