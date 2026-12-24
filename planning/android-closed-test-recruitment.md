# Android closed-test recruitment

[Planning index](README.md) · [Publishing ledger](approved-storefront-rollout.md#google-play-production-eligibility--2026-10-30) · [Launch message](../analysis/positioning-v1.md)

Prepared **2026-10-31** after the user requested help obtaining enough registered Android testers to release Glob2. The user selected **both personal invitations and public recruitment** and approved the exact Discord #general invitation below. That invitation is **posted and verified**. The user subsequently authorized personal recruitment to family and friends, with Android primary and iPhone interest welcomed. Fourteen people have been directly invited: eight through WhatsApp, four by individual email and two through Messenger. One additional referral follow-up asked a recipient to include another person; it is not counted as a direct invitation. No new participant enrollment or paid recruitment is recorded. This is a release-testing effort; the historical [three-player description interviews](three-player-recruitment.md) remain stopped and are not this cohort.

## Signup form — 2026-11-19

The user authorized creating a signup form for Android interest. The [Glob2 Android signup form](https://forms.gle/EK7fjtPZAryyHwhn6) is published; its [full responder URL](https://docs.google.com/forms/d/e/1FAIpQLScyFVQ-lpOIPFa1gcr3vkas9pEv-90ZcO01Y10KiDtQBjp3ow/viewform) is also available. A fresh Incognito load of the short link verified all three required fields and the Submit control without a required sign-in; Google offers optional sign-in to save progress. Email-format validation was verified. No response was submitted.

The form requires a Google Play email address with email-format validation, a preference for testing invitations, release updates or both, and explicit consent. Automatic account-email collection, sign-in/one-response restriction and public response summaries are off. The confirmation explains that closed-test enrollment is manual. Keep responses and contact details private and outside this repository; respect each person's selected contact preference.

This is an interest-intake form. A submission does not add someone to Play's eligible tester list, opt them into the closed test, establish installation or count toward the production gate. Admit willing testing volunteers through the current verified Play configuration before sending joining instructions. No response submission, response count, new outreach, tester admission or Play opt-in is established by creating the form. Existing posts have not been updated with this link.

## Self-serve joining through a Google Group — 2026-12-24

The signup form drew **0 responses** in the five weeks after 2026-11-19, so on 2026-12-24 the user chose to replace manual email admission with a Google Group anyone can join, and asked for a plain step-by-step walkthrough on the website ("No one really uses Google Groups, so its unlikely to be intuitive").

**Console state read 2026-12-24, before the change:** **3 testers opted in** (requirement unchanged: 12, continuously for 14 days), Main Testers email list **9 users**, Closed testing - Alpha on **0.11.9.6 (92814722)**, 178 countries. Last 28 days: 5 device acquisitions, 6 first opens, 7 monthly active devices. The console does not show which three accounts are opted in.

**Group:** [Globulation 2 Android Testers](https://groups.google.com/g/glob2-android-testers) (`glob2-android-testers@googlegroups.com`), created by the user's developer account. Settings: anyone on the web can see the group page and join without approval; only owners can post or view the member list; conversations visible to members only. The signed-out group page returned HTTP 200 with the group name. The non-member "Join group" flow has not been exercised with a second account.

**Existing testers carried over:** a Play track uses email lists *or* Google Groups, not both, so the nine Main Testers addresses were added to the group as direct members first (no welcome message; Google sends its own "added to group" notice). The member list showed all nine and the pending list showed none before the track was changed. Addresses stay outside this repository.

**Play change:** Closed testing - Alpha testers set to "Google Groups: glob2-android-testers@googlegroups.com", saved and **sent for review 2026-12-24** (Publishing overview: "Changes in review", quick checks running; Google quotes up to 7 days). Not yet approved. Until it is, eligibility still follows the email list, and a new group member cannot opt in. The Main Testers list itself was left in place.

**Website walkthrough:** [glob2-online-website#106](https://github.com/Globulation2/glob2-online-website/pull/106) adds [`/android-testing/`](https://glob2.online/android-testing/) (join the group → "Become a tester" → install from Play, with troubleshooting) and points the home banner and the downloads Android row at it instead of the form. It was first held for the Play review; the user then said: "We need to get this on our website. Don't wait until Google approves it." **Merged 2026-12-24** (`45a719e`) and deployed. Live check the same day: the page, home and downloads returned HTTP 200; home and downloads each link to the walkthrough; the walkthrough links to the group; no form link remains on those three pages.

**Downloads button, 2026-12-24:** [glob2-online-website#107](https://github.com/Globulation2/glob2-online-website/pull/107) replaced the small text link on the downloads page with a primary button under the Android heading ("Get it on Google Play: join the test in 3 steps →"); direct downloads became the secondary button. The user reviewed the rendered card locally before it shipped. Merged (`4351e18`), deployed, and the button was found in the live downloads page.

**Review outcome, 2026-12-24:** submission 17 ("Closed testing - Alpha", submitted 9:51 AM displayed local time) shows **Published** in Submission activity the same day, and Publishing overview reads "Last published on December 24, 2026" with no changes in review. The Testers tab shows the group address under Google Groups. The dashboard still reads **3 testers currently opted-in**, so the existing opt-ins carried over. The earlier gap for new group members is closed.

**Next:** confirm a fresh account can complete all three steps, which also checks the "Join group" wording in step 1. Existing Discord and Facebook posts still ask for a DM and have not been updated. The signup form remains published but is no longer linked from the website.

## Requirement and starting evidence

Fresh authenticated console inspection for this effort, **2026-10-31**, confirmed **0 currently opted-in testers**, **12 required continuously for the preceding 14 days**, **Apply for production disabled**, and **Production inactive**. Package `org.globulation2.glob2` has **Closed Alpha Active**, version **0.11.2.0 / code 87687438**, available in **178 countries**. The closed-testing release task is completed. The Testers tab uses **Email lists**; the selected **Main Testers** list has **4 eligible users**. **Google Groups is unselected.** Four allowlisted users do not equal four opted-in testers. This read-only inspection changed no settings. The [earlier console record](approved-storefront-rollout.md#google-console-publication-and-windows-availability-recheck--2026-10-31) is consistent; these counts are dated observations, not a live counter.

[Google's testing requirements](https://support.google.com/googleplay/android-developer/answer/14151465?hl=en-GB), checked **2026-10-31**, require at least **12 testers continuously opted in for the preceding 14 days when applying**. Internal testing does not qualify. Completing the threshold enables an application; it does not guarantee production access, release approval or public availability. Google asks about recruitment, engagement, feedback, fixes and readiness, and may require continued testing if engagement is insufficient. No mandatory daily opening time or session duration is specified in these requirements. Useful testing and honest feedback records support the production application.

**Working recruitment target: 20 real opted-in Android testers.** This is a proposed buffer for attrition, not a Google requirement or a verified available audience. At least 12 must satisfy the qualifying continuous period. Do not invent an eligibility date from signup totals: track the actual opt-in cohort and use the console's eligibility state. No qualifying period is recorded as started.

An expression of interest, addition to an email list or group, game-account registration, direct APK installation and Play opt-in are different events. None should be reported as the console's opted-in count without verification.

## Admission and installation checks

Participant onboarding uses these steps. End-to-end installation remains unverified; voluntary interest can be collected through the signup form above or the existing private invitation routes.

1. Use the verified email-list admission path: privately collect the Google account address used in Play, add it to the selected **Main Testers** list and save. Keep addresses and membership outside Git. Recheck settings before enrollment if the flow has changed; do not silently switch to a Google Group.
2. Verify the participant route using an eligible Google account and supported Android device. Confirm that the account can opt in, reach the Play installation page and open the actual closed-test version. Record observed device/build evidence without claiming unperformed runtime checks.
3. Confirm supported countries/devices and any current console restrictions. The 178-country observation does not mean every volunteer can install the app.
4. The published signup form supplements the **DMs to the account operating the approved Discord post** and private replies requested by existing invitations. With the recorded email allowlist, the Google account address used in Play is needed for eligibility; the form separately records contact preference and consent. Do not request passwords, recovery codes, birth dates or account access. Form submissions and actual Play admission remain separate records.
5. For additional public drafts, replace admission/contact placeholders with the agreed destination and obtain approval for the exact post/channel. Complete eligibility before telling an individual they can install.

Verified console destinations: [Join the Glob2 closed test](https://play.google.com/apps/testing/org.globulation2.glob2), [Play installation page](https://play.google.com/store/apps/details?id=org.globulation2.glob2), and [configured feedback destination](https://github.com/Globulation2/glob2/issues). The link alone may not admit someone who is missing from the selected eligibility list. A working eligible-account route is not evidence that an unrestricted public visitor can join. The configured GitHub issue tracker is public: ask testers to omit email/account details and personal information from bug reports.

[Google's enrollment instructions](https://support.google.com/googleplay/android-developer/answer/9845334?hl=en-CA), checked **2026-10-31**, explain that the actual Google account must be eligible before opting in. Someone already in internal testing must leave that test to access closed testing. Test link changes can take several hours to propagate. Google Play testing feedback is private; it is distinct from public GitHub issues and public store reviews.

## Recruitment routes

Use both routes chosen by the user. Personal invitations are authorized for the user's family and friends, with private contact selection kept outside this repository. The user has approved the exact Discord #general invitation and its DM intake; other public drafts still need approval for their named destinations. No audience size is inferred.

| Candidate | Evidence checked 2026-10-31 | Use / remaining dependency |
| --- | --- | --- |
| Personal contacts and referrals | Google suggests personal/professional networks as recruitment sources; the user selected this route. | Fourteen direct invitations verified: eight WhatsApp messages, four individual emails and two Messenger messages. One additional referral follow-up is recorded separately; invitation counts are not opted-in tester counts. |
| [Project Discord #general](https://discord.com/channels/1545968030155280415/1545968030901604423) | Accessible in an authenticated existing community account. The approved [invitation](https://discord.com/channels/1545968030155280415/1545968030901604423/1566119400434700410) was sent as `genixpro` October 31, 11:59 AM displayed local time, verified in full message history with an empty composer and screenshot. The website also links [this invite](https://discord.gg/xnVrafzMD). | Posted; DM intake selected. Membership/recruitment response and new opted-ins remain unmeasured. |
| [r/AndroidClosedTesting](https://www.reddit.com/r/AndroidClosedTesting/) | Public page displays test requests; current rules prohibit links to other subreddits and harassment. Its old 20-tester sticky is not the current Google requirement. | Prepare a clear test invitation after the admission route works. No reciprocal-testing commitment unless the user will perform real tests. Recheck current posting rules at publication. |
| [r/BaseBuildingGames](https://www.reddit.com/r/BaseBuildingGames/) | Own-project links allowed for games substantially featuring base building; engage in replies, avoid reposting, use text posts for videos. | Secondary audience route; accurate colony RTS description, current rule check and destination approval required. |
| [r/playmygame](https://www.reddit.com/r/playmygame/) | Requires currently freely playable game, direct playable link, developer participation, at most one post/month, no NDA and truthful claims. | Defer until closed enrollment genuinely works; seek moderator guidance if email admission friction does not fit the direct-play rule. |

Discord and the Facebook profile post below are completed posts; the remaining public channels are potential sources, not recruitment partners or completed posts. Do not mass-message members or promise rewards, ratings or automatic reciprocal participation.

**Facebook authentication history, October 31:** the user authorized two additional personal invitations and a broad profile recruitment post. The initial existing-account sign-in gate prevented action; at that point **0 Facebook direct messages and 0 profile posts had been sent**. The user subsequently completed sign-in, resolving that access gap. The profile post was then published as recorded below; the two direct invitations were subsequently sent and verified in their matched existing Messenger conversations, resolving that pending work. Recipient identities remain private.

The read-only Discord check also identified an earlier recruitment-path problem: a historical Android invitation used an **internal-test link**, and direct APK installation was also suggested. Neither establishes closed-test opt-in. The new invitation must consistently use the verified **closed** route after allowlist admission. No private volunteer details or correspondence are retained here.

## Recruitment and onboarding drafts

Use the approved colony/economy message. No compensation, review exchange, incentive, artificial engagement, release date or access guarantee is arranged. Any recruitment images must use the [approved image family](approved-storefront-rollout.md#approved-imagery-only--2026-10-30).

**Exact user-approved Discord #general invitation — posted and verified 2026-10-31**

[Sent invitation](https://discord.com/channels/1545968030155280415/1545968030901604423/1566119400434700410), displayed 11:59 AM local time. No DMs or additional posts were sent in this step; no enrollment is inferred from publication.

> Android players: we’re looking for 20 volunteers to help test Globulation 2 before its Google Play release. Build a colony, manage its economy, and handle rival pressure. Please stay opted in to the closed test for at least 14 days, play during that period, and share bugs or feedback. If you can help, DM me the email you use for Google Play—please don’t post it here. I’ll add you and send the closed-test joining steps. An APK install or internal-test enrollment doesn’t count toward this closed test.

**Draft invitation — pending verified intake and posting destination**

> **Help test Glob2 on Android: build a colony in contested territory**
>
> I'm working on Glob2 / Globulation 2, a real-time strategy game where you grow a colony, balance food and workers, and compete with rivals for land and resources. We're looking for Android volunteers for our Google Play closed test before we can apply for a public release.
>
> We'd like you to install through Google Play, try the game on several days over at least two weeks, and tell us about crashes, confusing controls and anything that makes colony building difficult. Please remain opted in throughout that period. This is an early test; critical feedback is useful and you can stop whenever you need to.
>
> To join: **[verified private intake or group route]**. If admission uses an email list, we'll privately need the Google account address you use in Play. Please don't post your email publicly. Once eligible, join at https://play.google.com/apps/testing/org.globulation2.glob2 and install with that same account.
>
> Send feedback through **[verified feedback destination]**. This invitation is for testing and feedback; no public review or rating is requested.

**Broad Facebook profile post — published and verified 2026-10-31**

The [published profile post](https://www.facebook.com/brad.arsenault.211964/posts/pfbid02QXZxxTuG9DtNRD1N3HsJBv4huwQ8f18LrQqKFH9CrFtYvdSjMZs3cADaX34NYksTl) was verified through a fresh reload. The existing **Public** audience setting was preserved. The exact prepared copy below was published; no boost, story or group cross-post was made. This is a publication receipt, not evidence of views, responses or opted-in testers.

> **Build a thriving colony in contested territory.**
>
> I'm getting Globulation 2 ready for its Android release and looking for around 20 volunteers for our Google Play closed test. Grow a colony, balance food and workers, and contend with rivals for land and resources.
>
> If you have an Android phone, can you stay opted in for at least 14 continuous days, play during that period, and share bugs or feedback? DM me the Google account email you use in Play so I can add you and send the closed-test joining steps—please don't post your email in the comments. An APK install or internal-test enrollment doesn't count toward this closed test.
>
> iPhone players are welcome to express interest too; our current TestFlight build is waiting for Apple's beta review, and I'll share joining steps after approval.
>
> More about the game: https://glob2.online/ . Thanks for helping me get this ready!

**Personal invitation — draft for the user to send**

> I'm getting Glob2 ready for an Android release and need real testers for its Google Play closed test. Would you be willing to install it, try the tutorial and a few colony-building games over two weeks, and tell me what works or breaks? Please stay opted in for at least 14 continuous days; you can stop whenever you need to. If interested, reply privately with the Google account address you use in Play so I can add you to the eligible tester list. I'll then send the opt-in/install steps. No public rating or review is needed.

**Private onboarding — after eligibility is confirmed**

> You're eligible for the Glob2 Android closed test. Open https://play.google.com/apps/testing/org.globulation2.glob2 while signed into the Google account admitted to the test, choose the opt-in option, then follow the Play installation link on your Android device. Check that Play uses the same account.
>
> Please reply once the game installs and opens, including your device model, Android version and game version. If you see an unavailable/ineligible message, tell us the exact message privately; don't send passwords or account screenshots containing private details.
>
> Try the tutorial or an initial colony session, then return on a few different days. Let us know what you tried, what worked and what went wrong through Google Play's private testing feedback, or report reproducible bugs at https://github.com/Globulation2/glob2/issues without private account details. Please stay opted in for at least 14 consecutive days from joining; opting out interrupts your qualifying period. You may leave whenever you choose. Thank you for helping us test the actual game.

## Personal outreach and iPhone availability — 2026-10-31

The user authorized warm personal invitations to family and friends, including other established friends found in connected correspondence. The invitations prioritize Android closed testing, ask willing volunteers to reply privately with their Play account address, and welcome iPhone interest without claiming immediate installation. No public review is requested. Recipient names, contact details, relationship evidence and private correspondence remain outside this public repository.

**Fourteen people were directly invited and send results verified: eight through WhatsApp, four by individual email and two through Messenger** from the user's selected personal account. The emails returned separate `SENT` receipts; the WhatsApp messages were verified in their respective conversations. One additional WhatsApp referral follow-up asked an invited recipient to include another person; that person is not counted as directly invited or reached. These are invitations, not accepted testers, installations or qualifying opt-ins. A later outreach batch added one WhatsApp invitation and one individual email invitation; the subsequent Facebook batch added two Messenger invitations. Both Messenger sends were verified by the visible sent messages and empty composers at 1:51 PM and 1:52 PM displayed local time. Those invitation sends did not establish responses or enrollments; the later follow-up below records the subsequent reply without treating it as test acceptance. Channel allocations avoided duplicate invitations.

**Onboarding follow-up and correction, October 31:** one WhatsApp follow-up was sent and verified **Delivered** at **1:46 PM displayed local time**, asking for a Play account address and supplying Android closed-test/store links, same-account instructions and the 14-day request. Subsequent reinspection established that the recipient had already identified iPhone use; the Android instructions were inappropriate. The earlier record's statement that no device had been confirmed was incorrect. This is **iPhone interest**, not an Android tester or eligibility admission. The user subsequently authorized finishing the correction. A corrective iOS message has **not been sent** because unstable composer input prevented exact-text verification; Send was not clicked. The cause is unverified, and no duplicate correction was sent. External TestFlight beta review remains pending. No tester-list change, new opt-in or installation was established. The last verified console evidence remains **4 eligible accounts / 0 opted-in testers**; message delivery and reinspection are not a new console count. Private reply content and participant identity are not recorded here.

An earlier read-only App Store Connect check found **no installable external TestFlight build**: the external group has **0 builds**, with **No Builds Available**. At that check, **iOS 0.11.400 / build 1002101** was **Ready to Submit** for beta review and assigned only to **Internal Testers**. The separate App Store version was **Waiting for Review**. No beta configuration, submission or invitation was changed in that read-only check; the later submission below supersedes its configuration state.

**Later October 31 update:** the same **iOS 0.11.400 / build 1002101** was assigned to the external testing group and submitted for **TestFlight beta review**. Fresh live verification showed **1 tester / 1 build**, **Waiting for Review**, and **81 days until expiry**. The What to Test notes request tutorial/Custom game, touch controls, readability, colony food/workers, performance, save/load and background/resume feedback with device/OS details; these are requested coverage, not passed-test claims. **Automatic notification is off**, so distribution must be handled after approval. This is a beta-review submission, not external approval or verified installability. No new binary, separate App Store submission, declarations or Apple tester invitations were made in this step. See the [publishing record](approved-storefront-rollout.md#ios-external-testflight-beta-submitted--2026-10-31).

Current iPhone wording reflects the submitted beta: “If you use an iPhone, I'd love your help too—let me know and I'll send the TestFlight steps once Apple approves the beta.” iPhone participation does not satisfy Android's closed-test requirement. Before sending installation instructions, complete external TestFlight availability checks and verify the actual invitation route.

## Useful testing and follow-through

This schedule is a proposed lightweight operating plan, not Google's required session frequency. Arrange check-ins only with volunteers who agree to receive them.

| Point | Tester activity | Organizer evidence/action |
| --- | --- | --- |
| Admission | Join eligible list/group privately, then opt in through Play | Record admission and reported opt-in separately; check aggregate console count. |
| First session | Install/open; try tutorial or a first colony; report controls, startup and device problems | Confirm actual build/device; triage blockers and record issues without private identifiers. |
| Days 3–5 | Return to the colony/game, try construction, food/work allocation and normal interruption/resume | Ask one concise check-in; record what was genuinely tested and remaining gaps. |
| Days 7–10 | Another session; revisit fixes if available; test save/load if applicable | Collect specific feedback, fixes and retest results. Do not claim coverage merely because someone stayed opted in. |
| Day 14 onward | Remain opted in through the qualification check; summarize experience | Check the console threshold and continuous period. Apply only when enabled and answers can accurately describe recruitment, engagement and improvements. |

Recruit beyond 12 initially and keep responding to installation problems. Replacement testers contribute after their own qualifying period; adding new names does not backdate continuity. Do not ask for scripted positive feedback or claim that mere registration proves testing.

## Private participant record

Keep the working roster in a private location outside this public repository. Use participant IDs in public summaries. A minimal private record can contain:

```text
Participant ID / permission for testing follow-ups:
Private admission account or group membership / admission confirmed date:
Reported Play opt-in date / installation and first-open confirmation:
Device / Android version / game version:
Sessions and features actually tried / feedback dates:
Issue references / fix and retest outcome:
Last agreed check-in / opted-out or unavailable status if known:
```

Avoid committing email addresses, handles, group membership, private messages or identifiable screenshots. Retain contact details only for operating this test; remove them when no longer needed. Report aggregate counts with observation dates and distinguish self-reports from console evidence.

## Execution ledger

| Work | Status / observation date | Evidence / next dependency |
| --- | --- | --- |
| Establish recorded production gate | Complete, dated evidence | October 31 console record: 0 opted in; 12 / 14 days; Apply disabled. |
| Refresh live count and tester configuration | Complete, read-only October 31 inspection | 0 opted in; selected Main Testers email list has 4 eligible entries; Groups unselected; configured feedback is GitHub issues. |
| Verify recruit installation route | Pending | Eligible-account opt-in and actual Android installation/open evidence needed. |
| Prepare invitation, onboarding and test cadence | Discord copy approved and posted; other drafts prepared | Exact Discord copy above; adapt remaining drafts to actual channel rules and agreed intake. |
| Publish Android interest signup form | Published and fresh Incognito responder page verified 2026-11-19 | [Signup form](https://forms.gle/EK7fjtPZAryyHwhn6); three required fields, Submit available, no required sign-in and email validation verified. No test submission or signup count recorded; manual Play admission still required. |
| Select private intake and roster location | Signup form added 2026-11-19; existing DM/reply intake retained | Keep form responses and any working roster outside Git. No participant identities belong in this repository. |
| Send or publish recruitment | Discord invitation posted and verified | [Exact sent message](https://discord.com/channels/1545968030155280415/1545968030901604423/1566119400434700410), October 31 11:59 AM displayed local time. Fourteen personal invitations also sent: eight WhatsApp, four email and two Messenger, plus one referral follow-up. Facebook profile post published and freshly verified; other public drafts await approval. |
| Send personal invitations | 14 direct invitations verified: 8 WhatsApp + 4 email + 2 Messenger; 1 additional referral follow-up | No acceptance, device, referred-person reach or Play-account enrollment inferred from delivery. |
| Publish Facebook profile post | Published; fresh reload verified | [Published post](https://www.facebook.com/brad.arsenault.211964/posts/pfbid02QXZxxTuG9DtNRD1N3HsJBv4huwQ8f18LrQqKFH9CrFtYvdSjMZs3cADaX34NYksTl), existing Public audience retained; no boost/story/groups or measured reach. |
| Send Facebook personal invitations | 2 Messenger invitations sent and verified | Sent-message receipts and empty composers in matched existing conversations, 1:51 PM and 1:52 PM displayed local time; included in fourteen direct invitations. Recipient identities remain private. |
| Correct onboarding for iPhone interest | Earlier Android follow-up Delivered; correction not sent | Reinspection found already-stated iPhone use, so Android instructions were inappropriate. Correction authorized but unsent: unstable composer input prevented exact-text verification. No Android eligibility admission, opt-in or installation verified. |
| Self-serve joining via Google Group | Group created and nine listed testers added 2026-12-24; Play tester-source change **published 2026-12-24**; website walkthrough live 2026-12-24 | See [self-serve joining](#self-serve-joining-through-a-google-group--2026-12-24). Next: a fresh-account run of all three steps. |
| Reach 20 real opted-ins | In progress: 3 opted in on 2026-12-24 | Planning target only; dated aggregate console checks needed. |
| Maintain qualifying cohort and collect feedback | Not started | At least 12 continuously opted in for 14 days; actual useful participation evidence. |
| Apply for production access | Blocked by current recorded gate | Confirm eligibility and answer recruitment/testing/readiness questions honestly. |
| Publish Android production release | Not completed | Production access plus current artifact/platform preflight; track separately in publishing ledger. |

Completed outreach recorded here consists of the approved Discord post, the Facebook profile post, fourteen direct personal invitations, one referral follow-up and one delivered onboarding follow-up whose Android instructions require correction for iPhone interest. No new enrollment, eligibility modification, paid recruitment, end-to-end installation, test completion or Android production release is claimed.
