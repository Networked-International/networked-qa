# Module Deep Dive: Community Management → Notifications

**Parent:** [`../README.md`](../README.md) · **Referenced by:** [`../../CLAUDE.md`](../../CLAUDE.md), [`community-management.md`](community-management.md) §4
**Related documents:** [`../architecture/notification-architecture.md`](../architecture/notification-architecture.md) (two-systems overview, trigger registry — **not duplicated here**) · [`../architecture/notification-event-catalog.md`](../architecture/notification-event-catalog.md) (per-event IDs) · [`../architecture/notification-dependency-map.md`](../architecture/notification-dependency-map.md) (trigger-level dependency table) · [`../architecture/module-dependency-map.md`](../architecture/module-dependency-map.md) · [`../architecture/settings-dependency-map.md`](../architecture/settings-dependency-map.md) · [`../architecture/roles-permissions-map.md`](../architecture/roles-permissions-map.md) · [`community-management-permissions.md`](community-management-permissions.md) §23 · [`../architecture/knowledge-graph.md`](../architecture/knowledge-graph.md) §13 · [`../business-rules/community-management-rules.md`](../business-rules/community-management-rules.md)

**Classification key:** CONFIRMED (explicitly provided by the business) · OBSERVED (seen directly in the QA application UI) · INFERRED (reasonable interpretation, not explicitly verified) · UNKNOWN (not yet investigated) · TO BE CONFIRMED (needs Product/Business sign-off).

**Note on duplication:** the two-systems distinction (trigger configuration vs. delivery infrastructure) and the base trigger registry already live in `notification-architecture.md` — this file does not restate them, it analyzes behavior, precedence, and cross-module relationships, and adds what this pass newly discovered (the user-level Notification Preferences modal, the in-app notification-center evidence, and the digest-frequency option set). Per-event IDs live in `notification-event-catalog.md`; the trigger-level dependency table lives in `notification-dependency-map.md`.

---

## 1. Notification Module Overview

**Purpose.** `Community Management → Notifications` is the community-wide switchboard that decides, for each content type, whether an action generates a notification at all and through which channel (In-App and/or Email). It does not itself deliver anything — delivery is split across two other systems: the platform-level `/notification` in-app inbox (renders In-App notifications) and `Community Management → Emails` (the ESP/SMTP connection that actually transmits the Email channel). — CONFIRMED (business framing) / OBSERVED (screen structure, live 2026-08-25)

**Who can access it / configure it.** Per BR-026 and `ADMIN-PERM-12` ("Who can adjust community settings?"), only Admin-level roles reach this screen by default; `PERM-CM-09` ("Change Community Email Notifications") is the corresponding Privileges-matrix row that could in principle extend this to another role. — OBSERVED / CONFIRMED (per the established Permissions-pass findings, not re-verified independently this pass)

**What notification types are controlled here (live, 2026-08-25):** General Posts, Events, Career Opportunities, Companies and Services, Fundraising Initiatives, Polls and Survey, Ask and Offer Help — each with an independent In-App checkbox and Email checkbox — plus a separate Email Digest row (frequency dropdown + its own Email checkbox) and a Chat row that is explicitly informational only ("Chat notifications are set individually by users rather than being managed at the community level"). All 7 trigger types were observed **checked ON for both In-App and Email** in the live test community, and Email Digest was set to **"Once a week"** with its Email checkbox checked. — OBSERVED (live screenshot, 2026-08-25)

**Community-wide vs. user-specific — the central architectural fact of this module:** settings are **not purely community-wide**. This screen sets the community's default gate (which triggers exist, and through which channel, for the community as a whole), but a second, independent layer — the user's own **Notification Preferences** (reached from the account/profile menu, not from Community Management) — lets each individual user further narrow what they personally see. Both layers are real and were directly observed this pass; how they combine is analyzed in §12. — OBSERVED (both screens exist) / TO BE CONFIRMED (exact combination logic)

**Which modules use the notification system:** Feed (General Posts), Events, Career Opportunities, Companies and Services, Fundraising Initiatives, Polls and Surveys, Ask and Offer Help are the seven directly configurable triggers. Beyond these seven, the live `/notification` inbox itself evidences additional notification-generating events not configurable on this screen at all: Profile visits, community invitations, join requests, and invitation acceptances (§11 has the full recipient-category breakdown). Chat/In-App Messaging is explicitly excluded from this screen and governed entirely by the user-level modal (§3, §12).

**Relationship with Email:** this screen decides *whether* an email should be sent for a given trigger; `Community Management → Emails` decides *whether it technically can be* (ESP connected and functional). Both must be satisfied for an email to actually arrive — this is unchanged from the existing `notification-architecture.md` §1 finding, restated here because it is foundational to every section below.

**Relationship with In-App Notifications:** the In-App checkbox per trigger determines whether an entry is created in the platform-level `/notification` inbox (confirmed to exist and to aggregate across communities — `notification-architecture.md` §2). This pass directly observed real inbox entries matching several of these trigger types (§5, §11).

**Relationship with User Notification Settings:** see §12 — this is the single most consequential relationship uncovered this pass, because the user-level modal was previously only inferred to exist (`notification-architecture.md` §3, "exact screen location TO BE CONFIRMED") and has now been directly opened and its contents captured.

**Relationship with Roles & Permissions:** the `ADMIN-PERM-12`/`PERM-CM-09` access-gate for *configuring* this screen is established; whether a role's Privileges (e.g., lacking `PERM-FEED-01` View) affects whether that role's members *receive* a notification for content they cannot see is the open question already flagged in `community-management-permissions.md` §23, restated and expanded here in §14.

**Relationship with Community Settings:** the recipient-scope control ("Who receives notifications?") uses the same three-tier pattern (All Community Members / By User Role / Only Super Admin) already VERIFIED in the Settings deep dive — reconfirmed live, unchanged, this pass.

---

## 2. Notification Settings Inventory

| Notification Setting | Type | Available Options | Default Value | Who Controls It | Trigger | Recipient | Channel | Affected Module | Affected Feature | Related Permission | Related Community Setting | Status |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Mute All Notifications | Button/action | On (mutes) — exact off-state mechanic not exercised | Not muted (observed) | Admin | N/A — a kill switch, not itself a trigger | All recipients of the community's notifications | Both | All | All | `ADMIN-PERM-12`/`PERM-CM-09` | N/A | OBSERVED (button exists) / TO BE CONFIRMED (exact effect — does it disable delivery, or just hide the toggles?) |
| Who receives notifications? | Dropdown, 3 options | All Community Members / By User Role / Only Super Admin | All Community Members (observed) | Admin | N/A — a recipient-scope filter applied across all triggers below | Varies by selection | Both | All 7 trigger types below | All | `ADMIN-PERM-12` | — | VERIFIED 2026-08-25 (re-confirmed live; options unchanged from the Settings-pass finding) |
| General Posts (In App / Email) | Two independent checkboxes | Checked / Unchecked | Both checked (observed) | Admin | New Feed post published | Per "Who receives notifications" | In-App and/or Email independently | Feed | Post creation | `PERM-FEED-02` (source action) | Content Visibility (governs who can see the post at all — separate gate, §15) | OBSERVED |
| Events (In App / Email) | Two independent checkboxes | Checked / Unchecked | Both checked (observed) | Admin | New event created | Per "Who receives notifications" | In-App and/or Email independently | Events | Event creation | `PERM-EVENTS-02` | — | OBSERVED |
| Career Opportunities (In App / Email) | Two independent checkboxes | Checked / Unchecked | Both checked (observed) | Admin | New career opportunity posted | Per "Who receives notifications" | In-App and/or Email independently | Career Opportunities | Posting | `PERM-CAREER-02` | — | OBSERVED |
| Companies and Services (In App / Email) | Two independent checkboxes | Checked / Unchecked | Both checked (observed) | Admin | New company/service posted | Per "Who receives notifications" | In-App and/or Email independently | Company Directory and Services | Posting | `PERM-COMPANY-02` | — | OBSERVED |
| Fundraising Initiatives (In App / Email) | Two independent checkboxes | Checked / Unchecked | Both checked (observed) | Admin | New fundraising initiative posted | Per "Who receives notifications" | In-App and/or Email independently | Fundraising Initiatives | Posting | `PERM-FUND-02` | — | OBSERVED |
| Polls and Survey (In App / Email) | Two independent checkboxes | Checked / Unchecked | Both checked (observed) | Admin | New poll/survey created | Per "Who receives notifications" | In-App and/or Email independently | Polls and Surveys | Creation | `PERM-POLLS-01` | — | OBSERVED |
| Ask and Offer Help (In App / Email) | Two independent checkboxes | Checked / Unchecked | Both checked (observed) | Admin | New Ask/Offer Help post (any of the 5 sub-types) | Per "Who receives notifications" | In-App and/or Email independently | Ask and Offer Help | Posting | `PERM-AOH-02/04/06/08/10` | — | OBSERVED |
| Email Digest (frequency) | Dropdown, 6 options | Daily / Every other day / Twice a week / Once a week / Twice a month / Once a month | Once a week (observed) | Admin | Batching of the 7 triggers above, Email channel only | Per "Who receives notifications," Email-eligible only | Email only | All 7 above | — | — | — | VERIFIED 2026-08-25 (full 6-option set captured live — previous documentation only listed 3 example options) |
| Email Digest (Email toggle) | Checkbox | Checked / Unchecked | Checked (observed) | Admin | Same as above | Same as above | Email only | All 7 above | — | — | — | OBSERVED |
| Chat | Informational only, no controls | N/A | N/A | Not admin-controlled — explicit in-app statement | Chat message | The message recipient | Per-user (outside this screen) | In-App Messaging | Messaging | `PERM-MSG-01` | — | OBSERVED |

**Do not assume a default beyond what was visible:** every "default" above reflects the live state of one specific test community (Wellness Warriors) on 2026-08-25, not a platform-wide default applied to every new community — whether a freshly created community starts with all 7 triggers pre-checked was **not tested** this pass. **TO BE CONFIRMED.**

---

## 3. Notification Channels

### Email
Sent to the user's registered email address, contingent on both the per-trigger Email checkbox (this screen) and a functioning ESP/SMTP connection (`Community Management → Emails`, per `notification-architecture.md` §1). — CONFIRMED/OBSERVED

### In-App Notification
Rendered inside the platform-level `/notification` inbox, confirmed this pass to be a real, populated feed with a visible unread-count badge on the bell icon (observed live: **"8"** unread) and two filter tabs, **"All Notifications"** and **"Only Following."** A **"Mark all as read"** action exists. Full behavior in §24. — OBSERVED (2026-08-25, live data)

### Email Digest
A batched Email-only summary, governed by its own frequency dropdown (6 options, §2) and its own Email checkbox, independent of each trigger's individual Email checkbox. Full analysis in §13.

### Additional channels actually present (not invented)
This pass surfaced a **fourth channel-adjacent surface not previously documented**: a user-level **Chat push-notification** mechanism, referenced in the Notification Preferences modal as "Notification alerts are only pushed to your mobile device" (§12). This is a mobile push channel, distinct from the general "In-App" channel, but it applies **only to Chat**, not to the 7 community-wide trigger types on the admin Notifications screen. It is not exposed anywhere on the admin-configurable side. — OBSERVED (text captured live) / TO BE CONFIRMED (whether push exists for non-Chat triggers — no evidence either way was found)

**No other channel was found.** Desktop-app-specific delivery (referenced via "Mattermost Desktop Apps," see §12) is a delivery *surface* for the existing In-App/push channels, not a new channel in its own right, as far as directly observed.

---

## 4. Notification Flow (Generic Model)

```
User Action
   │
   ▼
Business Event (e.g., post published, event created, join request submitted)
   │
   ▼
Notification Rule (does this event type have a configured trigger at all?)
   │
   ▼
Check Community Notification Setting (Community Management → Notifications: is this trigger's
   In-App/Email checkbox on? Is "Who receives notifications" scoped to include this user?)
   │
   ▼
Check User Notification Preference (the user's own Notification Preferences modal — Community
   Notifications: "all important" / "relevant to me" / "none," per channel — CONCEPTUAL, §12)
   │
   ▼
Identify Recipient (§11 — Content Owner, Actor, Mentioned User, Community Member, Admin, etc.)
   │
   ▼
Determine Channel (In-App and/or Email, per the two checks above)
   │
   ▼
Generate Notification
   │
   ▼
Email / In-App / Digest
   │
   ▼
Notification History (the `/notification` inbox — read/unread state, per §24)
```

**Confirmed vs. conceptual, step by step:** "Business Event," "Check Community Notification Setting," "Determine Channel," "Generate Notification," and "Notification History" are OBSERVED — each has a directly-inspected UI counterpart (the Notifications screen, the checkboxes, the `/notification` inbox). "Notification Rule" as a discrete internal step is INFERRED (the app doesn't expose a rule engine; this is a reasonable model of what must happen between an event and a checkbox check). **"Check User Notification Preference" is the most conceptual step in this diagram** — the modal exists and its controls were captured (§12), but no live test recorded a case of the two layers actually disagreeing, so whether this check-order (community setting first, then user preference) is the *actual* evaluation order, or whether the two are evaluated independently/in parallel, is **TO BE CONFIRMED**. "Identify Recipient" is a synthesis of §11's categories, not a single observed step in the app's own architecture.

---

## 5. Post Created Notification

**Direct evidence this pass:** the live `/notification` inbox for the Admin account (Sandeep Rastogi) contained multiple entries reading **"june01_user03 posted a new Update"** and **"Gupteswar Sahu posted a new Update"** — i.e., the logged-in Admin received in-app notifications for posts **authored by other users**, confirming the General Posts trigger fires for community members other than the author. — OBSERVED (live, 2026-08-25)

| Question | Answer |
|---|---|
| Who receives the notification? | Per "Who receives notifications" (All Community Members, By User Role, or Only Super Admin) — confirmed the admin account receives it for others' posts; whether every plain member also receives it (vs. only admin-tier roles) was not independently tested with a non-admin login. **TO BE CONFIRMED** (see also the general Hidden/Disabled/Denied gap logged in `community-management-permissions.md` §24/§27, which applies here too). |
| Does the author receive it? | **UNKNOWN.** No self-authored post's notification entry was identified in the inbox this pass (the admin account's own posts, if any, were not distinguished in the captured data). Not assumed either way. |
| Do followers receive it? | **UNKNOWN.** "Member Following" (`PERM-FOLLOW-01/02`) exists as a Privileges group, but no evidence ties Follow status specifically to the General Posts notification trigger as opposed to the blanket "Who receives notifications" scope. |
| Do community administrators receive it? | **CONFIRMED by direct observation** — yes, the Admin account received these notifications. |
| Do moderators receive it? | **UNKNOWN** — not tested with a Moderator-role login. |
| Does recipient permission matter (e.g., does a role lacking `PERM-FEED-01` View still get notified)? | **TO BE CONFIRMED** — this is the general Permission↔Notification question already flagged as unresolved in `community-management-permissions.md` §23; not newly resolved this pass. |
| Does post visibility matter? | **TO BE CONFIRMED** — Content Visibility (a Community Setting) governs non-member access to Feed generally (BR-012-adjacent pattern); whether it also suppresses the notification event itself, or only the ability to click through and view it, is untested. |
| Does community membership matter? | **INFERRED** — "Who receives notifications" is scoped to "Community Members," implying non-members do not receive it; not independently tested by attempting non-member access. |
| Does user notification preference matter? | **TO BE CONFIRMED** — see §12; the user-level "Community Notifications" relevance tiers plausibly filter this, but no test toggled a user's own preference and re-checked delivery. |
| Does Feed setting matter? | **CONFIRMED by structural inference, not directly re-tested this pass** — if Feed itself is disabled (Features registry), BR-001 removes the module and, by extension, its notification trigger (see §16 for the general Feature↔Notification analysis). |

---

## 6. Like Notification

**No Like notification was observed in the live `/notification` inbox this pass**, despite the inbox containing 24+ entries spanning Profile visits, Events, Feed posts, invitations, and join requests. This is a **negative finding, explicitly logged rather than glossed over**: either (a) no Like event occurred in the test data during the captured window, or (b) Likes do not generate a notification at all in this application. Neither can be distinguished from the evidence gathered. **TO BE CONFIRMED.**

| Question | Answer |
|---|---|
| Who receives the Like notification? | **UNKNOWN** — no confirmed instance observed. |
| Does the post owner receive it? | **UNKNOWN.** |
| Can the recipient disable it? | **INFERRED, conditionally** — if a Like notification exists at all, it would presumably fall under the "General Posts" trigger or an unlisted dedicated trigger; neither is confirmed. There is no "Likes" row on the admin Notifications screen distinct from "General Posts," so if Likes notify at all, they are not independently toggle-able from Posts. **TO BE CONFIRMED.** |
| Does Feed permission affect it? | **TO BE CONFIRMED** — same open question as §5/§14. |
| Does post visibility affect it? | **TO BE CONFIRMED.** |
| Does user notification setting affect it? | **TO BE CONFIRMED.** |

This entire section is marked **TO BE CONFIRMED end-to-end** — nothing here should be treated as a confirmed product behavior.

---

## 7. Comment Notification

Same negative-finding situation as Likes: **no "commented on your post" notification was observed** in the captured inbox data this pass.

| Candidate recipient | Status |
|---|---|
| Post owner | UNKNOWN — not observed, not ruled out |
| Previous commenters | UNKNOWN |
| Mentioned users | UNKNOWN — though the user-level modal's "Words That Trigger Mentions" section (§12) confirms a **Chat-specific** mention-notification mechanism exists; whether an equivalent exists for Feed comments specifically was not observed |
| Community administrators | UNKNOWN |
| Moderators | UNKNOWN |

**No assumption is made about any of these.** The Feed Privileges matrix has a combined "Add/View Comments" checkbox (`PERM-FEED-04`, per `community-management-permissions.md` §6), itself already flagged there as ambiguous between "can't comment" and "can't see comments" — that ambiguity compounds here, since it's not established whether disabling `PERM-FEED-04` would also suppress a hypothetical comment notification. **Entire section: TO BE CONFIRMED.**

---

## 8. Share Notification

**No evidence of a Share notification was found.** The Feed Privileges matrix's Share item (`PERM-FEED-05`) is described as sharing "content to external Networked communities" (per `roles-permissions-map.md` §3) — a cross-community action, which makes a notification plausible (the destination community's members might be notified of new shared content) but this was **not observed, not tested, and not assumed.**

Per the explicit instruction: **documenting the absence explicitly** — Share does not appear as a named trigger on the admin Notifications screen (only the 7 listed in §2), and no Share-triggered entry appeared in the live inbox. **Status: UNKNOWN whether Share generates any notification at all.**

---

## 9. Other Feed Notifications

| Candidate trigger | Evidence | Status |
|---|---|---|
| Mention | A mention-notification mechanism is confirmed to exist for **Chat** specifically ("Words That Trigger Mentions," §12) | CONFIRMED (Chat only) / UNKNOWN (Feed) |
| Follow | `PERM-FOLLOW-01/02` (Member Following) exists as a permission group; no follow-notification event observed | UNKNOWN |
| Save | No Media Center "save" notification observed | UNKNOWN |
| Report | Business input describes a badge/count indicator for Reported Content (BR-025), not confirmed as a discrete notification event this pass or the Permissions pass before it | TO BE CONFIRMED (carried forward, unchanged) |
| Content approval | See §10 below — the most direct evidence gathered this pass | Partially addressed, see §10 |
| Content declined | See §10 | Partially addressed, see §10 |
| Content published (post-approval) | See §10 | Partially addressed, see §10 |
| Content hidden | `PERM-REPORT-03` (Hide) exists as a moderation privilege; no hidden-content notification observed | UNKNOWN |
| Post moderation (general) | No general moderation-action notification observed | UNKNOWN |

Per instruction, **only Content Approval-adjacent events have any directly gathered evidence** (§10); every other row above is UNKNOWN, not CONFIRMED, and is listed here specifically so it is not silently omitted from the catalog.

---

## 10. Content Approval Notifications

The Two-Step Posting/Content Approval chain itself (`Create Post → Two-Step Posting → Pending Approval → Admin Approval/Decline`) is fully documented structurally in `community-management-permissions.md` §7 — not repeated here. This section addresses only the **notification** layer of that chain.

| Question | Answer |
|---|---|
| 1. Does admin receive a notification when content is submitted for approval? | **TO BE CONFIRMED.** The Content Pending Approval queue exists and is gated by the Two-Step Posting toggle (BR-005), but the live test community had Two-Step Posting **Off** this pass (as in the Permissions pass), and the queue was empty — so no live submission-notification event could be captured. BR-025 (business-stated) claims a badge/count indicator, not confirmed as a push-style notification. |
| 2. Does the author receive a notification when their post is approved/declined? | **TO BE CONFIRMED** — same gap; BR-024 (admins can approve directly from the Feed page) is itself still TO BE CONFIRMED from the earlier pass and was not re-tested here. |
| 3. Is email sent for either event? | **UNKNOWN** — Content Approval does not appear as a named trigger row on the admin Notifications screen (§2); if a notification exists for it, its channel configuration surface was not located. |
| 4. Is an in-app notification sent? | **UNKNOWN** — same reasoning; no Content-Approval-related entry appeared in the live inbox capture. |
| 5. What happens after approval? | Per BR-003/BR-005 (established), the post is expected to publish to Feed; whether that publish event itself then re-triggers the General Posts notification (i.e., does the post "count" as newly created at approval time, generating a fresh notification to the community) is **UNKNOWN and untested.** |
| 6. What happens after decline? | **UNKNOWN** whether the author is notified of the decline, or simply finds the post missing. |
| 7. Does Pending Approval count/red-dot trigger a notification? | **TO BE CONFIRMED**, unchanged from the Permissions pass — both moderation queues remained empty this pass too, so the badge/indicator could not be exercised. |
| 8. Are moderators also notified? | **UNKNOWN** — no Moderator-role login was tested. |

**This entire section remains substantially open.** The one new, mildly useful negative finding this pass: Content Approval does not have a dedicated row on the admin-configurable Notifications screen the way Feed/Events/etc. do — if it notifies anyone, that configuration surface either doesn't exist, is bundled invisibly into "General Posts," or lives somewhere not yet located. **Flagged for a future test pass that actually turns Two-Step Posting on and submits a real post**, since neither this pass nor the Permissions pass exercised that toggle live.

---

## 11. Notification Recipient Architecture

**Recipient categories actually observed or directly implied in live data**, versus categories from the brief's checklist that were not evidenced:

| Category | Evidence this pass | Status |
|---|---|---|
| Content Owner | Not directly confirmed as a distinct recipient rule (no "someone commented on **your** post" entry observed) | UNKNOWN |
| Actor | N/A — the actor is the trigger source, not a recipient, in every observed case | — |
| Mentioned User | Confirmed for Chat only (§9, §12) | CONFIRMED (Chat) / UNKNOWN (Feed) |
| Follower | Not directly confirmed | UNKNOWN |
| Community Member | **CONFIRMED** — "Who receives notifications" = All Community Members is the live default, and General Posts/Events notifications were observed reaching a member (the admin, who is also a member) | CONFIRMED |
| Community Admin | **CONFIRMED** — join-request and invitation-acceptance notifications were observed reaching the Admin account specifically, with an actionable "Send Message" button that a plain member likely would not see (not independently verified with a non-admin login) | CONFIRMED (admin receives) / TO BE CONFIRMED (whether member-facing equivalent exists) |
| Moderator | Not tested | UNKNOWN |
| Role-based Recipient | **CONFIRMED to exist as a configuration option** ("By User Role" in "Who receives notifications") though not exercised live (community was set to All Community Members) | CONFIRMED (option exists) / UNKNOWN (exact role-targeting behavior) |
| Subscriber | Not observed in this pass's inbox data; Subscriber is a Newsletter-specific concept (§22) | UNKNOWN |
| Purchaser | Not observed; relevant to Offers (§23) | UNKNOWN |
| Event Participant | Not directly tested (no RSVP-confirmation notification observed) | UNKNOWN |
| Applicant | **CONFIRMED indirectly** — "X requested to join the community" notifications were observed, meaning the admin (reviewer) is notified of the applicant's action; whether the *applicant* is notified of the admin's decision was not observed | CONFIRMED (admin side) / UNKNOWN (applicant side) |
| Referrer | Not observed | UNKNOWN |
| Other — platform-level community invite | **CONFIRMED**, newly observed this pass: "Networked Support invited you to join Harambea. Please accept to join their community." — a cross-community invitation notification distinct from anything on the community-admin Notifications screen | CONFIRMED |
| Other — invitation acceptance | **CONFIRMED**, newly observed: "X accepted their invitation to join [Community]. They are now part of the community." with a "Send Message" action button | CONFIRMED |
| Other — Profile visit | **CONFIRMED**, newly observed: "Someone visited your Profile" | CONFIRMED |

**Trigger → Recipient Rule → Recipient → Channel**, for every category with direct evidence:

```
General Posts / Events (published)   → "Who receives notifications" scope → Community Member (incl. Admin) → In-App + Email
Join request submitted               → Applications-privilege holder      → Community Admin                → In-App (observed)
Invitation accepted                  → Inviter / Admin                    → Community Admin                → In-App (observed, actionable)
Community invitation sent            → The invited individual             → Invited User (even pre-membership) → In-App (observed, platform-level)
Profile visited                      → The profile owner                  → Profile Owner                   → In-App (observed)
```

---

## 12. User-Specific Notification Settings

This is the single most significant discovery of this pass: a **Notification Preferences** modal, reached from the account/profile menu (`My Profile ▾ → Notification Preferences`), independent of `Community Management → Notifications` entirely — confirming and resolving the prior "exact screen location TO BE CONFIRMED" item from `notification-architecture.md` §3.

**Structure observed (Notifications tab of the modal; the modal also has Display and Advanced tabs, not explored — out of scope for notification behavior):**

| Section | Sub-control | Options observed |
|---|---|---|
| In-App Notifications | Community Notifications | For all important notifications / Only notifications relevant to me / No notifications |
| In-App Notifications | Chat Notifications | For all activity / Only for mentions and direct messages / Never |
| In-App Notifications | Chat Sound | On / Off / "Upstairs" (a named sound option — captured verbatim, not altered) |
| Email Notifications | Community Notifications | For all important notifications / Only notifications relevant to me / No notifications (same 3-tier pattern, mirrored for the Email channel) |
| Email Notifications | Chat Email Notifications | On / Off — "Email notifications are sent for mentions and direct messages when you are offline or away for more than 5 minutes." (exact in-app text) |
| Notifications Trigger points | Trigger push notifications when | Online, away or offline / Away or offline / Offline — "Notification alerts are only pushed to your mobile device when your availability matches the selection above." |
| Notifications Trigger points | Words That Trigger Mentions | First name / username / channel-wide mentions (@channel, @all, @here) / custom comma-separated words |
| Notifications Trigger points | Reply notifications | Notify on threads I start or participate in / Notify only on threads I start / Do not notify unless mentioned |

**A major structural observation, not previously documented anywhere in this knowledge base:** the bulk of this modal (Chat Notifications, Chat Sound, Chat Email Notifications, push-trigger conditions, mention-word triggers, reply-thread rules) is **Chat/In-App-Messaging-specific configuration**, and the in-app text explicitly references **"Mattermost Desktop Apps"** twice (once under Chat Notifications, once under Chat Sound). This is a concrete, verbatim-captured clue that the Chat/In-App-Messaging subsystem is built on, or closely modeled after, the open-source Mattermost platform. This is offered as an **INFERRED architectural note**, not a confirmed vendor relationship — it was not independently corroborated (e.g., no API endpoint or vendor documentation was checked), but the UI string itself is a direct quote, not a guess.

**The one sub-control that is NOT Chat-specific — and the one that actually intersects with `Community Management → Notifications` — is "Community Notifications"**, appearing identically under both the In-App and the Email sections, with the three-tier relevance filter (all-important / relevant-to-me / none). This is the real answer to "does the application have a user-specific notification setting distinct from the community-admin one" — **yes, confirmed**, and it is this specific control, not the Chat-related ones around it.

**Now, precedence — answered exactly as far as evidence allows, with no invention beyond it:**

| Question | Answer |
|---|---|
| Can Community Admin enable/disable notification types? | **CONFIRMED** — the 7 trigger checkboxes on `Community Management → Notifications`. |
| Can the user enable/disable notification types? | **CONFIRMED**, but at a coarser granularity — the user's "Community Notifications" control offers only 3 relevance tiers (all-important / relevant-to-me / none), not a per-trigger-type toggle matching the admin's 7 rows. |
| Do user settings override community settings? | **TO BE CONFIRMED.** No live test toggled one against the other and observed the result. The most defensible hypothesis, based purely on the two controls' shapes, is that they compose (community admin decides which trigger types exist at all; user's relevance tier further filters within what the admin allows) rather than either one unilaterally overriding the other — but this is a **hypothesis, not a confirmed behavior.** |
| Do community settings override user settings? | Same answer, same caveat — **TO BE CONFIRMED**, not assumed in either direction. |
| Must both be enabled? | **TO BE CONFIRMED** — plausible given the granularity mismatch, but untested. |
| Are some notifications mandatory (cannot be turned off by either layer)? | **UNKNOWN.** No "cannot be disabled" indicator was observed on any control in either screen. |

**This entire precedence question is left explicitly unresolved, per instruction**, with the concrete hypothesis stated only as a hypothesis: `Final Notification Behavior = Community Setting (trigger exists?) AND User Preference (relevance tier passes?)`.

---

## 13. Email Digest

| Question | Answer |
|---|---|
| Digest Frequency options | **VERIFIED 2026-08-25, full set:** Daily, Every other day, Twice a week, Once a week, Twice a month, Once a month (6 options — supersedes the prior partial 3-option listing in `notification-architecture.md`) |
| Current value (live) | Once a week |
| Which notifications are included? | **INFERRED** — the same 7 trigger types listed on the same screen (General Posts through Ask and Offer Help); the UI does not show an explicit "what's included in the digest" preview, so this is inferred from layout proximity, not a confirmed inclusion list. **TO BE CONFIRMED.** |
| Can users control digest frequency? | **UNKNOWN** — the Digest frequency dropdown lives only on the admin Notifications screen; no equivalent frequency control was found in the user's Notification Preferences modal (which controls relevance tiers, not cadence). **TO BE CONFIRMED** whether a user-level override exists elsewhere. |
| Can admins control it? | **CONFIRMED** — directly, via the dropdown. |
| What happens if email notifications are disabled (per-trigger Email checkboxes all off)? | **UNKNOWN** — untested whether the Digest becomes a no-op, or whether Digest has independent inclusion logic regardless of the per-trigger Email checkboxes. |
| Does digest work independently from real-time email? | **INFERRED** — the Digest has its own separate Email checkbox distinct from each trigger's own Email checkbox, suggesting independent control, but whether a user who receives real-time emails is ALSO included in the digest (double delivery) or whether digest is only for users who have real-time Email off was **not tested.** **TO BE CONFIRMED.** |
| What timezone is used? | **UNKNOWN** — not exposed anywhere in the observed UI. |
| What happens if no notifications exist in the period? | **UNKNOWN** — not tested (would require waiting a full cadence period with no qualifying events). |

```
Digest Frequency (admin-set)
   │
   ▼
Notification Collection (conceptual — INFERRED, not an observed internal mechanism)
   │
   ▼
Recipient (per "Who receives notifications" — not independently re-verified for Digest specifically)
   │
   ▼
Email Generation (TO BE CONFIRMED mechanism)
   │
   ▼
Delivery (same ESP dependency as real-time email, per notification-architecture.md §1)
```

---

## 14. Notification + Roles & Permissions

Restating and extending the question already opened in `community-management-permissions.md` §23, now organized per-module as the brief requests. **No answer is assumed for any row below** — this table exists to make the gap visible, not to fill it with inference dressed as fact.

| Module | Does lacking the module's core View/Interact permission suppress the corresponding notification? | Status |
|---|---|---|
| Feed | If User B lacks `PERM-FEED-01` (View), should User B still be notified of a new post? | UNKNOWN |
| Comments | If User B lacks `PERM-FEED-04`, should User B be notified of a reply? | UNKNOWN (compounded by the unresolved View-vs-comment ambiguity in `community-management-permissions.md` §6) |
| Likes | No Like notification was even confirmed to exist (§6) — the permission question is moot until that is resolved | UNKNOWN |
| Events | If User B lacks `PERM-EVENTS-01` (View), should User B be notified of a new event? | UNKNOWN |
| Groups/Spaces | If User B lacks `PERM-SPACES-02` (View), should User B be notified of Space activity? | UNKNOWN |
| Courses | Courses does not appear as a Notifications-screen trigger row at all — no dedicated Course-notification mechanism was found | UNKNOWN whether one exists elsewhere |
| Offers | See §23 — no purchase/publish notification was observed | UNKNOWN |
| Messages | Confirmed **structurally different** — Chat is per-user, not permission-gated by `PERM-MSG-01` in the same way (a Restriction, `REST-03`, is the actual peer-to-peer block here, not the View-style Privilege pattern) | Partially answered — see `community-management-permissions.md` §13 for the Restriction-vs-Permission precedence question, which is the real open item here |
| Career Opportunities / Company Directory / Fundraising | Same shape as Feed/Events — untested | UNKNOWN |
| Newsletter | Structurally different — see §22, Newsletter's recipient model (Subscriber-based) is independent of the Privileges-matrix View permission | Partially answered |

**Required business rule where unknown, stated explicitly as a gap to close (not answered here):** *"For any content-type module, does a recipient's lack of the View/Interact privilege for that module suppress the notification event, redirect it, or leave it undisturbed (i.e., the user is notified of something they then cannot open)?"* This single question, if answered by the product owner, would resolve every UNKNOWN row in this table at once — it is the same underlying mechanism repeated per module, not 10 independent unknowns.

---

## 15. Notification + Visibility

```
Can User Receive Notification?
   │
   ▼
Can User Access Community?  (Community Visibility Setting — e.g., a Private community's Lock Screen, BR-012)
   │
   ▼
Can User Access Feature?  (Feature enabled/disabled — BR-001)
   │
   ▼
Can User View Content?  (Content Visibility Setting, and/or the relevant PERM-<GROUP>-01 View privilege)
   │
   ▼
Is User Eligible Recipient?  ("Who receives notifications" scope — All Members / By Role / Only Super Admin)
   │
   ▼
Is Notification Enabled?  (the trigger's In-App/Email checkbox, AND — per §12 — the user's own relevance-tier preference)
   │
   ▼
Send Notification
```

**Every arrow above is CONCEPTUAL, not a confirmed execution order.** Each individual box is independently OBSERVED to exist as a real control somewhere in the application (Community Visibility, Feature toggles, Content Visibility, the View privileges, the recipient-scope dropdown, the trigger checkboxes, the user preference modal) — what is **not confirmed** is that the application evaluates them in this specific sequence, or indeed that a failure at any one step short-circuits the rest rather than the notification being generated and then simply undeliverable/unopenable. This diagram is offered as the clearest reusable conceptual model, explicitly labeled as such, consistent with §15's own instruction to separate confirmed behavior from conceptual behavior.

**Restriction** (peer-to-peer, `REST-NN`) is deliberately drawn out of this chain — it is not a general visibility gate but a role-pair-specific block (`community-management-permissions.md` §18), and its interaction with notifications specifically was not tested this pass (e.g., does a user with `REST-03` configured against them still receive a "new message" notification from a Restricted sender, or is the message itself blocked before any notification event fires?). **UNKNOWN, flagged as its own open item, not folded into the diagram above.**

---

## 16. Notification + Feature Settings

| Feature | Confirmed/Inferred behavior when Disabled |
|---|---|
| Feed | **CONFIRMED by structural pattern (BR-001)** — disabling Feed removes the module, its Privileges group, and (by direct implication, not independently re-tested this pass) its "General Posts" notification trigger row from the Notifications screen entirely | INFERRED extension of a CONFIRMED base rule |
| Events | Same pattern expected — untested this pass | INFERRED |
| Career Opportunities / Companies and Services / Fundraising Initiatives / Polls and Surveys / Ask and Offer Help | Same pattern expected for all five, since all seven trigger rows on the Notifications screen correspond 1:1 to a Feature-registry entry | INFERRED |
| Courses | Not a Notifications-screen trigger row to begin with (§14) — disabling it presumably has no notification-toggle to remove, since none was found enabled either | UNKNOWN |
| Newsletter | Not a Notifications-screen trigger row — Newsletter's own delivery mechanism is independent (§22) | UNKNOWN |
| Offers | Not a Notifications-screen trigger row (§23) | UNKNOWN |
| Groups/Spaces | Not a Notifications-screen trigger row; Spaces has its own "Global Setting… Space-customizable" banner pattern, raising the still-open question of whether Spaces has independent notification configuration (`module-dependency-map.md` Open Items, carried forward unchanged) | UNKNOWN |
| Messaging | Explicitly and structurally independent of the Features-registry-driven pattern — Chat bypasses community configuration entirely (confirmed, `notification-architecture.md` §1) | CONFIRMED (independent) |

**The brief's instruction not to assume all modules behave identically is directly borne out by the data:** only 7 of the many modules referenced in this knowledge base have a Notifications-screen row at all. For the other modules (Courses, Newsletter, Offers, Spaces), it cannot even be established that Feature-disable *would* remove a notification trigger, because no trigger was found to disable in the first place. This is recorded as a genuine gap, not smoothed over into a false consistency.

---

## 17. Module-Wise Notification Map

| Module | Trigger | Recipient | Email | In-App | Digest | Setting Dependency | Permission Dependency | Status |
|---|---|---|---|---|---|---|---|---|
| Feed | New post ("General Posts") | Who receives notifications scope | ✓ | ✓ | ✓ (inferred inclusion) | Notifications → General Posts; Features → Feed | `PERM-FEED-02` (source), View-recipient question open | OBSERVED (trigger) / UNKNOWN (recipient-permission interaction) |
| Directory | — | — | — | — | — | — | — | UNKNOWN — no Directory-specific trigger found |
| Events | New event | Who receives notifications scope | ✓ | ✓ | ✓ (inferred) | Notifications → Events; Features → Events | `PERM-EVENTS-02` | OBSERVED (trigger) |
| Courses | — | — | — | — | — | — | — | UNKNOWN — no trigger row found |
| Career Opportunities | New posting | Who receives notifications scope | ✓ | ✓ | ✓ (inferred) | Notifications → Career Opportunities | `PERM-CAREER-02` | OBSERVED |
| Fundraising | New initiative | Who receives notifications scope | ✓ | ✓ | ✓ (inferred) | Notifications → Fundraising Initiatives | `PERM-FUND-02` | OBSERVED |
| Company & Services | New posting | Who receives notifications scope | ✓ | ✓ | ✓ (inferred) | Notifications → Companies and Services | `PERM-COMPANY-02` | OBSERVED |
| Newsletter | Newsletter sent (business input) | Selected Subscriber list | Presumed (it IS an email) | Not applicable — Newsletter Email is a distinct system (§22) | Not applicable | Subscriber list, not this Notifications screen | Not Privileges-matrix-gated in the same way | CONFIRMED structurally distinct (§22) / UNKNOWN exact mechanics |
| Groups / Spaces | Possible: new post in a followed Space | Members following/joined that Space | UNKNOWN | Plausible, per "Only Following" inbox filter | UNKNOWN | Not a Notifications-screen row | `PERM-SPACES-02` | TO BE CONFIRMED (carried forward unchanged from `notification-architecture.md`) |
| Messaging | Chat message received | Message recipient | Per user's own Chat Email setting (§12) | Per user's own Chat Notifications setting (§12) | Not applicable | Per-user only, not this screen | `PERM-MSG-01` (Permission) / `REST-03` (Restriction) | CONFIRMED (per-user, not admin-configured) |
| Offers | Created/Published/Purchased | UNKNOWN | UNKNOWN | UNKNOWN | UNKNOWN | Not a Notifications-screen row | `PERM-OFFERS-01/02` | UNKNOWN (§23) |
| Invitations | Invitation sent/accepted | Inviter and/or Admin | UNKNOWN | ✓ (observed: "accepted their invitation…") | UNKNOWN | Not this screen — platform-level | `PERM-INVITATI-01` | OBSERVED (event occurs, in-app) |
| Applications | Join request submitted | Admin/Applications-privilege holder | UNKNOWN | ✓ (observed: "requested to join…") | UNKNOWN | Settings → Join Process (Approval Required path) | `PERM-APPLICAT-01` | OBSERVED (event occurs, in-app) |
| Referrals | Referral submitted | Admin/Referrals-privilege holder | UNKNOWN | UNKNOWN — not observed this pass | UNKNOWN | Not this screen | `PERM-REFERRAL-02` | TO BE CONFIRMED (unchanged) |
| Content Approval | Submitted/Approved/Declined | Admin, Author | UNKNOWN | UNKNOWN — queue empty this pass, untestable | UNKNOWN | Permissions → Enable Two Step Posting | `PERM-APPROVAL-01/02` | TO BE CONFIRMED (§10) |
| Reported Content | Content reported | Admin/Report-privilege holder | UNKNOWN | UNKNOWN — badge claimed (BR-025), not confirmed as a discrete notification | UNKNOWN | Not this screen | `PERM-REPORT-01` | TO BE CONFIRMED (unchanged) |
| Membership | Invitation accepted → member | Inviter/Admin | UNKNOWN | ✓ (observed) | UNKNOWN | Invite module | User Management privileges | OBSERVED (in-app) |
| Billing | — | — | — | — | — | — | — | UNKNOWN — no Billing-triggered notification observed |
| Profile | Profile visited | Profile owner | UNKNOWN | ✓ (observed: "Someone visited your Profile") | UNKNOWN | Not this screen — platform layer | None identified | OBSERVED (in-app) |
| Community Management | Settings/Role/Permission changes | UNKNOWN | UNKNOWN | UNKNOWN | UNKNOWN | Not this screen | `PERM-CM-04/05/06/07` | UNKNOWN (§20) |

Only rows with direct observation (this pass or the prior Settings/Permissions passes) carry an OBSERVED/CONFIRMED status; every UNKNOWN cell above is left blank or marked rather than filled with a plausible-sounding guess, per the standing instruction.

---

## 18. Notification Event Catalog

A full, ID-assigned catalog of every discovered/hypothesized notification event lives in the new dedicated file: [`../architecture/notification-event-catalog.md`](../architecture/notification-event-catalog.md) — not duplicated here, per the no-duplication rule. That file is the source of truth for `NOTIF-<MODULE>-NNN` IDs.

---

## 19. Notification Template Architecture

**Not observed this pass.** No screen exposing editable notification templates (subject line, message body, variable placeholders) was found anywhere in `Community Management → Notifications` or `→ Emails`. The Notifications screen exposes only on/off toggles and the recipient-scope/digest-frequency dropdowns — no message-content editing surface. The Emails screen (per `community-management.md` §4) exposes only ESP connection plumbing, not template content.

**Status: NOT OBSERVED / TO BE CONFIRMED.** It remains possible that templates exist behind a screen not reached this pass (e.g., a dedicated "Email Templates" area not linked from the explored navigation), but none was found. Per instruction, no template content is invented here.

---

## 20. Notification + Admin / Moderation

| Action | Does an admin/moderator receive a notification? |
|---|---|
| Reported Content submitted | TO BE CONFIRMED — BR-025 claims a badge, not independently confirmed as a notification-center event; queue was empty this pass |
| Content Pending Approval submitted | TO BE CONFIRMED — same reasoning, §10 |
| Content Approval action taken (approve/decline) | UNKNOWN whether the *acting* admin's action is itself logged/notified to other admins |
| User Blocking (`PERM-CM-02`) | UNKNOWN — not tested |
| User Removal (`PERM-CM-01`) | UNKNOWN — not tested |
| Role Changes (`PERM-CM-03`/`05`) | UNKNOWN — not tested; plausible candidate for a "your role has changed" notification to the affected *user*, not just other admins, but this was not observed |
| Permission Changes (`PERM-CM-06`) | UNKNOWN |
| Community Settings Changes | UNKNOWN — no confirmation/audit-trail notification was observed when Settings or Notifications screens themselves were edited during this or prior passes |

**No assumption made for any row.** This is a consolidated register of admin-action-adjacent notification questions, all open.

---

## 21. Notification + Membership

**Confirmed chain, directly observed this pass:**

```
Invitation sent (platform or community-level)
   │
   ▼
Invitee notified: "X invited you to join [Community]. Please accept to join their community."  — OBSERVED (live, cross-community example: Harambea)
   │
   ▼
Invitee accepts → becomes a Member
   │
   ▼
Admin/Inviter notified: "X accepted their invitation to join [Community]. They are now part of the community." + actionable "Send Message" button — OBSERVED (live, multiple instances)
   │
   ▼
Role Assignment (per the invite's configured role, per community-management.md §16) — not independently re-observed this pass
   │
   ▼
Access — governed by the newly-assigned Role's Permissions/Restrictions (community-management-permissions.md)
   │
   ▼
Notifications — the new member now falls under "Who receives notifications" scope going forward (INFERRED, not independently tested with a brand-new member account)
```

**Paid Community chain (Stripe → Membership Plan → Payment → Membership → Access → Notification):** **no part of this chain's notification layer was tested this pass.** The Stripe/Membership Plan mechanics themselves are already documented (`community-management.md` §11–12, `module-dependency-map.md`), but whether a successful payment or plan-based join triggers any notification (to the payer, to the admin, or both) was not observed. **UNKNOWN, not assumed.**

---

## 22. Notification + Newsletter / Subscribers

**Explicitly and deliberately kept as two separate systems, per instruction — not conflated:**

- **Newsletter Email**: composed by an admin, sent to a selected Subscriber-list segment (`community-management.md` §19, `module-dependency-map.md` row "Subscriber → Feeds → Newsletter"). This is a direct, admin-initiated bulk email, not a triggered/event-driven notification. A Subscriber can exist as "Non Member" (BR-021) — meaning Newsletter's recipient pool is **not** the same population as "Who receives notifications" (which is scoped to Community Members).
- **Application Notification Email**: the per-trigger Email checkboxes on `Community Management → Notifications` (§2), which fire on discrete in-app events (a new post, a new event, etc.) to community members.

**These do not share a configuration screen, a recipient model, or (as far as observed) a delivery trigger.** Newsletter is a manually-composed-and-sent campaign; Notification Emails are automatically triggered by application events. No evidence suggests they share the same underlying email-sending code path, though this was not independently verified at a technical level (both presumably route through the same ESP connection from `Community Management → Emails`, since that is the only ESP configuration surface found — **INFERRED**, not confirmed).

---

## 23. Notification + Offers

**No Offer-related notification was observed anywhere in this pass** — the live inbox contained no "offer" entries, and the Offers screen itself was not navigated into during this pass (consistent with the gap already logged in `community-management-permissions.md` §19).

| Candidate event | Status |
|---|---|
| Offer Created | UNKNOWN |
| Offer Published | UNKNOWN |
| Offer Purchased | UNKNOWN |
| Payment (Offers-related) | UNKNOWN |
| Review | UNKNOWN — no review/rating mechanism was even confirmed to exist for Offers |

```
Offers → Billing → Stripe → Purchaser → Notification
```

**Every arrow in this chain is UNKNOWN/TO BE CONFIRMED.** The only confirmed adjacent fact is that Stripe connection is a prerequisite for Membership Plans generally (`module-dependency-map.md` row 32); whether Offers reuses that same Stripe connection for its own payment flow, and whether that flow notifies anyone, was not tested.

---

## 24. Notification + In-App Notification Module

**Directly observed this pass, at `/notification`:**

| Question | Answer |
|---|---|
| What appears in the notification center? | Confirmed live entries spanning: Profile visits, Events postings, Feed post updates, cross-community invitations, join requests, invitation acceptances (§11 has the full list with exact captured text) |
| Can notifications be marked read/unread? | **CONFIRMED** — a "Mark all as read" action exists. Individual per-item read/unread marking was not separately tested (only the bulk action was observed), so item-level toggling is **TO BE CONFIRMED.** |
| Does notification history exist? | **CONFIRMED** — entries dated as far back as "2 Months" were visible in a single scroll, indicating a persistent history, not just a transient toast |
| Are notifications deleted? | **UNKNOWN** — no delete/dismiss action was found; only "Mark all as read" |
| Does clicking a notification open the related feature? | **UNKNOWN — not tested this pass** (no notification was clicked through to verify deep-linking behavior) |
| Does an unread count exist? | **CONFIRMED** — the bell icon displayed a live unread-count badge ("8") throughout this pass, until the `/notification` page was visited, after which the badge was no longer observed on a subsequent page load (**INFERRED** that visiting the inbox clears or reduces the count — not independently isolated from other possible causes, e.g., a page-load timing artifact) |
| Filter options | **CONFIRMED**: "All Notifications" and "Only Following" tabs exist |

```
Notification Configuration (Community Management -> Notifications, + user Notification Preferences)
   │
   ▼
Notification Event (a business event matching an enabled trigger)
   │
   ▼
In-App Notification (rendered as an entry in /notification)
   │
   ▼
Notification Center (aggregation, filtering, read-state, history — all CONFIRMED to exist; deep-linking and deletion UNKNOWN)
```

---

## 25. Notification Knowledge Graph

New Mermaid diagrams added to [`../architecture/knowledge-graph.md`](../architecture/knowledge-graph.md) §13 — not reproduced here, per the no-duplication rule. That section includes the generic Feature→Event→NotificationRule→Recipient/Channel graph (per the brief's own example), a module-specific Post-Created flow using this pass's live evidence, and a Permission/Restriction↔Notification-eligibility diagram reflecting the open questions in §14/§15 above.

---

## 26. Notification Business Rules (`CM-NOTIF-NNN`)

| Rule ID | Business Rule | Trigger | Condition | Recipient | Channel | Affected Modules | Source | Status |
|---|---|---|---|---|---|---|---|---|
| CM-NOTIF-001 | The Email Digest frequency offers six cadence options, not the three previously documented | N/A — configuration option, not an event | Admin opens the Digest frequency dropdown | N/A | Email | All 7 Notifications-screen trigger types | Live UI (`Community Management → Notifications`) | VERIFIED 2026-08-25 |
| CM-NOTIF-002 | A user-specific Notification Preferences modal exists, independent of the community-admin Notifications screen, offering a 3-tier relevance filter ("all important" / "relevant to me" / "none") applied identically to both the In-App and Email channels | N/A — configuration surface | User opens Notification Preferences from the account menu | The user themselves | Both (mirrored controls) | All 7 community-wide trigger types, conceptually | Live UI (account/profile menu → Notification Preferences) | VERIFIED 2026-08-25 |
| CM-NOTIF-003 | The great majority of the Notification Preferences modal's controls (Chat Notifications, Chat Sound, Chat Email Notifications, push-trigger conditions, mention-word triggers, reply-thread rules) govern Chat/In-App-Messaging specifically, not the community-wide trigger types on the admin Notifications screen | N/A — configuration surface | User opens Notification Preferences | The user themselves | In-App, Email (push), per-Chat | In-App Messaging / Chat only | Live UI, explicit "Mattermost Desktop Apps" text | VERIFIED 2026-08-25 |
| CM-NOTIF-004 | The community-admin Notifications screen received a full re-verification of the 7-trigger, In-App/Email-checkbox-per-trigger structure, all currently enabled in the live test community | General Posts / Events / Career Opportunities / Companies and Services / Fundraising Initiatives / Polls and Survey / Ask and Offer Help | N/A — structural confirmation | Per "Who receives notifications" | In-App and/or Email | Feed, Events, Career Opportunities, Company Directory and Services, Fundraising Initiatives, Polls and Surveys, Ask and Offer Help | Live UI | VERIFIED 2026-08-25 |
| CM-NOTIF-005 | Community invitations, join requests, invitation acceptances, and profile visits all generate confirmed In-App notifications, none of which have a corresponding configuration row on the admin Notifications screen | Various (invite sent, join requested, invite accepted, profile visited) | N/A — always-on as far as observed | Invitee / Admin / Profile owner (per event) | In-App (confirmed); Email UNKNOWN | Invitations, Applications, Current Users, Profile | Live `/notification` inbox data | VERIFIED 2026-08-25 (events occur) / TO BE CONFIRMED (whether Email is also sent for any of these, and whether they are admin-configurable anywhere) |
| CM-NOTIF-006 | No Like, Comment, or Share notification was observed in the live test data, despite Feed activity existing in the community | Like / Comment / Share (Feed) | N/A — negative finding | N/A | N/A | Feed | Absence of evidence in live `/notification` inbox | TO BE CONFIRMED (absence is not proof of non-existence) |
| CM-NOTIF-007 | Newsletter Email and community-admin-configured Notification Email are two structurally independent systems with different recipient pools (Subscriber list, which may include Non-Members, vs. Community Members) | Newsletter send | N/A | Subscriber-list segment (Newsletter) vs. Community Member (Notifications) | Email (both, structurally distinct) | Newsletter, Subscriber, Notifications | `community-management.md` §19, live Notifications screen structure | CONFIRMED (structural distinction) |

---

## 27. Notification QA Impact (High-Level Categories)

| Category | What to design coverage for |
|---|---|
| Notification enabled / disabled | Each of the 7 admin trigger checkboxes, independently, In-App and Email |
| Email enabled / disabled | Per-trigger Email checkbox, plus the separate Email Digest Email checkbox |
| In-App enabled / disabled | Per-trigger In-App checkbox |
| Digest enabled / disabled | The Digest row's own Email checkbox, independent of per-trigger Email state |
| User preference enabled / disabled | The 3-tier Community Notifications relevance filter, both In-App and Email variants, and their still-unconfirmed interaction with the admin-level toggles (§12) |
| Different roles | Admin vs. Moderator vs. Contributor vs. Viewer — none but Admin was tested this pass for notification receipt |
| Different permissions | Whether lacking a module's View privilege suppresses that module's notification (§14) — entirely untested |
| Different visibility settings | Community Visibility / Content Visibility interacting with notification delivery (§15) — conceptual only |
| Member / Non-member | "Who receives notifications" = Community Members; non-member behavior untested |
| Logged-in / Logged-out | Not directly relevant to most triggers (member-only), but relevant to whether an invitation notification (which precedes membership) behaves differently pre-login |
| Admin / Moderator | Admin confirmed to receive; Moderator untested |
| Content owner | Whether the post author receives their own General-Posts notification — untested (§5) |
| Mentioned user | Confirmed for Chat; untested for Feed (§7, §9) |
| Multiple recipients | "Who receives notifications" = By User Role, targeting more than one role simultaneously — configuration option exists, not exercised |
| Cross-module regression | Changing a Notifications-screen toggle should be checked against every one of the 7 mapped modules, plus the still-unmapped modules (Courses, Newsletter, Offers, Spaces) to confirm they are genuinely unaffected, not just unobserved |

---

## 28. Notification Dependency Matrix

Full table lives in the new dedicated file: [`../architecture/notification-dependency-map.md`](../architecture/notification-dependency-map.md) — not duplicated here.

---

## 29. Consolidated Unknown / TO BE CONFIRMED Register

1. Exact effect of "Mute All Notifications" — full suppression vs. just hiding the toggles (§2).
2. Whether a freshly created community starts with all 7 triggers pre-enabled by platform default (§2).
3. Whether push notifications exist for any trigger beyond Chat (§3).
4. The actual evaluation order/interaction between Community Setting and User Preference — composition, override, or independent (§4, §12).
5. Whether the post author receives their own General-Posts notification (§5).
6. Whether Follow status affects General-Posts notification delivery (§5).
7. Whether Likes generate any notification at all (§6) — entirely unconfirmed either way.
8. Whether Comments generate any notification, and to whom (§7).
9. Whether Share generates any notification (§8).
10. Mention/Follow/Save/Report/Hide/Moderation notifications for Feed specifically — all UNKNOWN (§9).
11. The full Content Approval notification chain — submission, approval, decline, badge (§10) — untestable this pass due to Two-Step Posting being Off with an empty queue, same as the Permissions pass.
12. Whether the "Upstairs" chat sound name and "Mattermost Desktop Apps" references indicate an actual Mattermost integration or white-labeled fork — architecturally interesting but not confirmed beyond the verbatim UI text (§12).
13. Whether Digest frequency is user-overridable anywhere (§13).
14. Digest timezone and empty-period behavior (§13).
15. The Permission↔Notification suppression question, per module (§14) — the single highest-leverage open question, since one product-owner answer would resolve ~10 rows at once.
16. The full conceptual visibility-gating chain (§15) — no confirmed execution order.
17. Restriction↔Notification interaction — does a `REST-03`-blocked sender's message still generate a notification event before being blocked (§15)?
18. Feature-disable behavior for Courses/Newsletter/Offers/Spaces notifications, since none of these has a confirmed trigger to begin with (§16).
19. Admin/Moderation action notifications — blocking, removal, role changes, permission changes, settings changes — all UNKNOWN (§20).
20. Paid-community (Stripe/Membership Plan) notification behavior — entirely untested (§21).
21. Whether Newsletter and Notification Email share an underlying send pathway (§22) — inferred only.
22. The entire Offers notification chain (§23).
23. Per-item read/unread marking, delete/dismiss, and click-through deep-linking in the notification center (§24).

---

## 30. Recommended Next Documentation Step

Per the fixed per-module analysis order in `../../CLAUDE.md`, **Roles** remains the next new-module stage (Permissions was completed before this Notifications pass, which was inserted per explicit user request ahead of the fixed order — noted here so the sequencing stays traceable). Two candidates for the most valuable *next* action, in order of leverage:

1. **A live test that actually exercises the untested mechanisms**: turn Two-Step Posting On and submit a real post (closes §10 almost entirely); trigger a Like and a Comment from a second test account and check the inbox (closes §6/§7); toggle a user's own Community Notifications relevance tier and re-check delivery (closes the central §12 precedence question). This single test session would resolve more open items than any further reading of static UI text.
2. **Per the fixed order**, a dedicated **Roles** deep-dive (role creation/deletion mechanics, the Owner super-role's exact behavior, custom-role lifecycle) — unblocked and ready to start.

**Per the standing instruction, individual Feed features (Create Post, Like, Comment, Share as user-facing functionality deep-dives) were NOT started this pass** — only their notification-adjacent behavior was analyzed, and only insofar as evidence directly supported it.

---

## Changelog

- **2026-08-25:** Initial creation. Full 30-section Community Management → Notifications deep dive. Key new findings: the user-specific Notification Preferences modal (previously only inferred to exist) was located and fully captured, including the 3-tier Community Notifications relevance filter and the Chat/Mattermost-specific controls surrounding it; the Email Digest frequency set was corrected from 3 to 6 options; live in-app notification-center data was captured, confirming several previously-unconfirmed event types (Profile visit, community invitation, join request, invitation acceptance) while also producing a significant negative finding (no Like/Comment/Share notification observed); the Permission↔Notification and Restriction↔Notification questions were carried forward and organized per-module rather than resolved (none of the underlying mechanisms were exercisable live this pass). Business rules `CM-NOTIF-001`–`007` added. Companion files created: `../architecture/notification-event-catalog.md`, `../architecture/notification-dependency-map.md`.
