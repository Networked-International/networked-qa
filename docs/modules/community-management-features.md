# Module Deep Dive: Community Management → Feature Settings

**Parent:** [`../README.md`](../README.md) · **Referenced by:** [`../../CLAUDE.md`](../../CLAUDE.md), [`community-management.md`](community-management.md) §5
**Related documents:** [`../architecture/feature-dependency-map.md`](../architecture/feature-dependency-map.md) (Feature → Controlled By → Depends On table — **not duplicated here**) · [`../architecture/module-dependency-map.md`](../architecture/module-dependency-map.md) · [`../architecture/settings-dependency-map.md`](../architecture/settings-dependency-map.md) · [`../architecture/roles-permissions-map.md`](../architecture/roles-permissions-map.md) · [`community-management-permissions.md`](community-management-permissions.md) · [`community-management-notifications.md`](community-management-notifications.md) · [`../architecture/notification-architecture.md`](../architecture/notification-architecture.md) · [`../architecture/knowledge-graph.md`](../architecture/knowledge-graph.md) §14 · [`../business-rules/community-management-rules.md`](../business-rules/community-management-rules.md)

**Classification key:** CONFIRMED (explicitly provided by the business) · OBSERVED (seen directly in the QA application UI) · INFERRED (reasonable interpretation, not explicitly verified) · UNKNOWN (not yet investigated) · TO BE CONFIRMED (needs Product/Business sign-off).

**The central distinction this file establishes, permanently, for the whole knowledge base:**

| Layer | Controls | Scope |
|---|---|---|
| **Community Setting** | Community-level behavior (discoverability, content visibility, join process — see `community-management-settings.md`) | Community |
| **Feature Setting** | Whether a feature/module is **available at all** (this file) | Feature |
| **Role** | Which access group a user belongs to | User (via Role assignment) |
| **Permission** | What a Role **can do**, once a feature is available | Role |
| **Restriction** | A peer-to-peer block that limits specific user access regardless of Permission | User pair |
| **Notification Setting** | Whether/how a notification is generated and delivered for an event | Notification |

These six layers were previously scattered across four different deep-dive files with no single place stating how they differ from each other. This file is that place, and every future module doc should point here rather than re-explaining the distinction.

---

## 1. Feature Settings Overview

**Purpose.** `Community Management → Features` (live URL: `/community-management/feature`, singular) is the master switchboard that determines whether a module **exists in the community at all**. It is upstream of every other control layer: a feature must be enabled here before its Settings, Permissions, Roles, Restrictions, or Notifications configuration means anything (BR-001, re-confirmed structurally this pass, though not re-tested live — see §3). — CONFIRMED (business framing) / OBSERVED (screen structure, live 2026-08-25)

**Who can access it / modify it.** Per the established Permissions-pass findings, `ADMIN-PERM-12` ("Who can adjust community settings?") and `PERM-CM-04` ("Change Features," in the Community Management Privileges group) gate this screen; BR-026 confirms only Admin-level roles reach it by default. Not independently re-verified with a non-Admin login this pass. — CONFIRMED (carried forward)

**What features can be controlled here (live, 2026-08-25):** 32 individually-toggleable features across four groups:

- **Popular Features (20):** In-App Messaging, Feed, Courses, Directory, Newsletter, Events, Media Center, Spaces, Analytics, Polls and Surveys, Career Opportunities, Company Directory and Services, Member Following, Website Builder, Offers, Fundraising Initiatives, Ask and Offer Help, Huddle, Webinar, Monetization.
- **Community Features (4):** Community Welcome Message, Community Guidelines and Expectations, Community Questions and Interests, Community Feedback Center.
- **Moderation Features (3):** Report Content, Automated Content Moderation, Content Approval.
- **Invitation Features (5):** Invitations, Applications, Referrals, Bulk Invite, Branded Emails.

**Every single one of these 32 features was observed enabled (toggle ON) in the live test community.** This is itself a finding worth stating plainly: **no disabled feature existed to observe passively this pass**, and — consistent with the no-mutation policy maintained across the Settings, Permissions, and Notifications passes (Two-Step Posting was likewise never flipped live) — **no feature was toggled off during this pass either.** Every claim below about "what happens when a feature is disabled" is therefore INFERRED from structural evidence (BR-001, the Feature-registry pattern already established) or explicitly marked TO BE CONFIRMED, never asserted as directly observed. This is the single largest gap in this file and is called out again in §29.

**What happens when a feature is enabled (directly observed):** the feature's card shows a blue/filled toggle; for Popular Features, a rename (pencil) icon becomes available; the feature's Privileges group appears in the Roles & Permissions Set Permissions matrix (per the already-established `community-management-permissions.md` findings); the feature may or may not appear in the top-nav bar or the "More" dropdown (§9 — nav placement was found to be **not** 1:1 with enabled state).

**Whether disabling a feature affects existing data / users / permissions / notifications / navigation / direct URLs / APIs:** every one of these is addressed in its own section below (§3, §9, §10, §11) — none is answered here in the overview, and none is answered with confidence, because none was tested live.

---

## 2. Feature Settings Inventory

Per-feature attributes, drawing only on what was directly observed. **"Existing Data Impact," "Affected Notifications," and "Affected Workflow" columns are marked TO BE CONFIRMED for every row** unless a specific cross-reference already established the relationship in a prior pass (e.g., Content Approval's link to Two-Step Posting) — none of these were newly tested this pass.

| Feature Name | Feature Setting Group | Default State (this community) | Rename Available | Related Community Setting | Related Permissions (group) | Related Roles | Affected UI (nav) | Status |
|---|---|---|---|---|---|---|---|---|
| In-App Messaging | Popular | Enabled | Yes | — | `PERM-MSG-01` | Role-configurable | Not in top nav/More (reached via message icon, not confirmed this pass) | OBSERVED (toggle state) |
| Feed (renamed "Wellness Feed") | Popular | Enabled | Yes (renamed) | Content Visibility | `PERM-FEED-01..06` | Role-configurable | Top nav (icon), confirmed live | OBSERVED |
| Courses (renamed "Fitness Courses") | Popular | Enabled | Yes (renamed) | — | `PERM-COURSES-01/02` | Role-configurable | "More" dropdown, confirmed live | OBSERVED |
| Directory | Popular | Enabled | Yes | Content Visibility, Community Discovery | `PERM-DIRECTOR-01..03` | Role-configurable | Top nav (icon), confirmed live | OBSERVED |
| Newsletter (renamed "Health Newsletter") | Popular | Enabled | Yes (renamed) | — | `PERM-NEWSLETT-01/02` | Role-configurable | "More" dropdown, confirmed live | OBSERVED |
| Events | Popular | Enabled | Yes | — | `PERM-EVENTS-01..04` | Role-configurable | Top nav (icon), confirmed live | OBSERVED |
| Media Center | Popular | Enabled | Yes | — | `PERM-MEDIA-01..05` | Role-configurable | "More" dropdown, confirmed live | OBSERVED |
| Spaces | Popular | Enabled | Yes | Vertical Menu Visibility | `PERM-SPACES-01..03` | Role-configurable | "More" dropdown, confirmed live | OBSERVED |
| Analytics | Popular | Enabled | Yes | — | `PERM-ANALYTIC-01` | Role-configurable (Admin-only per feature description: "Available to admin(s) only") | **Not** in top nav or "More" dropdown despite being enabled | OBSERVED (absence from nav) |
| Polls and Surveys | Popular | Enabled | Yes | — | `PERM-POLLS-01/02` | Role-configurable | **Not** in top nav or "More" dropdown despite being enabled | OBSERVED (absence from nav) |
| Career Opportunities (renamed "Job Opportunity") | Popular | Enabled | Yes (renamed) | — | `PERM-CAREER-01..03` | Role-configurable | "More" dropdown, confirmed live | OBSERVED |
| Company Directory and Services | Popular | Enabled | Yes | — | `PERM-COMPANY-01/02` | Role-configurable | "More" dropdown, confirmed live | OBSERVED |
| Member Following | Popular | Enabled | Yes | — | `PERM-FOLLOW-01/02` | Role-configurable | **Not** in top nav or "More" dropdown despite being enabled | OBSERVED (absence from nav) |
| Website Builder | Popular | Enabled | Yes | Domain (custom domain prerequisite, BR-013) | `PERM-WEB-01` | Role-configurable | **Not** in top nav or "More" dropdown despite being enabled (reached via Community Management → Website instead) | OBSERVED |
| Offers | Popular | Enabled | Yes | — | `PERM-OFFERS-01/02` | Role-configurable | "More" dropdown, confirmed live (marked "New") | OBSERVED |
| Fundraising Initiatives | Popular | Enabled | Yes | — | `PERM-FUND-01/02` | Role-configurable | "More" dropdown, confirmed live | OBSERVED |
| Ask and Offer Help | Popular | Enabled | Yes | — | `PERM-AOH-01..10` | Role-configurable | **Not** in top nav or "More" dropdown despite being enabled | OBSERVED (absence from nav) |
| Huddle | Popular | Enabled | Yes | — | `PERM-HUDDLE-01/02` | Role-configurable | **Not** in top nav or "More" dropdown despite being enabled | OBSERVED (absence from nav) |
| Webinar | Popular | Enabled | Yes | — | `PERM-WEBINAR-01/02` | Role-configurable | Present as a top-bar action button ("Webinar"), distinct from the "More" dropdown pattern | OBSERVED |
| Monetization | Popular | Enabled | Yes | Identity Verification, Connect Stripe | None identified as a distinct Privileges-matrix group | Admin-configured | **Not** in top nav or "More" dropdown — reached via Community Management → Connect Stripe/Membership Plans instead | OBSERVED |
| Community Welcome Message | Community | Enabled | **No** (no pencil icon on this card group) | — | `PERM-CWM-01/02` | Role-configurable | Not applicable — content surface, not a nav destination | OBSERVED |
| Community Guidelines and Expectations | Community | Enabled | No | — | `PERM-CGE-01/02` | Role-configurable | Not applicable | OBSERVED |
| Community Questions and Interests | Community | Enabled | No | — | `PERM-CQI-01/02` | Role-configurable | Not applicable — onboarding flow | OBSERVED |
| Community Feedback Center | Community | Enabled | No | — | `PERM-FEEDBACK-01/02` | Role-configurable | Not applicable | OBSERVED |
| Report Content | Moderation | Enabled | No | — | `PERM-REPORT-01/02/03` | Role-configurable | Community Management → Reported Content (admin-only screen) | OBSERVED |
| Automated Content Moderation | Moderation | Enabled | No | — | None identified as a distinct Privileges-matrix item | Not role-configurable in the Privileges matrix — appears to be a system-level toggle | OBSERVED |
| Content Approval | Moderation | Enabled | No | — | `PERM-APPROVAL-01/02` | Role-configurable | Community Management → Content Pending Approval (admin-only screen) | **OBSERVED — see §4 for the significant Feature-vs-Permission finding: this Feature toggle is ON while the separate "Enable Two Step Posting" Permission-screen toggle is OFF** |
| Invitations | Invitation | Enabled | No | — | `PERM-INVITATI-01` | Role-configurable | Top-bar "Invite" button | OBSERVED |
| Applications | Invitation | Enabled | No | Join Process (Settings) | `PERM-APPLICAT-01` | Role-configurable | Community Management → Applications (admin-only screen) | OBSERVED |
| Referrals | Invitation | Enabled | No | — | `PERM-REFERRAL-01/02` | Role-configurable | Community Management → Referrals (admin-only screen) | OBSERVED |
| Bulk Invite | Invitation | Enabled | No | — | `PERM-BULK-01` | Role-configurable | Reached via the Invite flow, not a standalone nav item | OBSERVED |
| Branded Emails | Invitation | Enabled | No | — | None identified as a distinct Privileges-matrix item | Not role-configurable in the Privileges matrix — appears to be a capability flag, not a screen | OBSERVED |

**A structural observation from this table, stated plainly:** only the 20 **Popular Features** carry a rename (pencil) icon. The Community, Moderation, and Invitation Features groups do not offer renaming at all — **CONFIRMED by direct UI inspection**, not previously documented anywhere in this knowledge base.

---

## 3. Enable / Disable Model

**Feature Disabled (conceptual chain — NOT independently tested this pass):**

```
Feature Disabled
   │
   ▼
Feature unavailable  — INFERRED from BR-001 (a disabled Feature removes the module from nav/composer/Privileges matrix) — re-confirmed structurally, not re-tested live
   │
   ▼
Navigation/UI behavior  — TO BE CONFIRMED: does the nav item disappear (Hidden), grey out (Disabled), or remain visible but error on click (Access Denied)? Same three-way distinction already left open in community-management-permissions.md §24 — not resolved here either
   │
   ▼
User access  — TO BE CONFIRMED: presumably denied, but the exact denial mechanism (redirect, 404, disabled page, login page) is untested — see §10
   │
   ▼
Permissions  — INFERRED: the feature's Privileges-matrix group presumably disappears from Set Permissions (consistent with BR-001's stated behavior for Feed), not independently re-verified for any feature other than Feed's original observation
   │
   ▼
Notifications  — TO BE CONFIRMED: does the corresponding Notifications-screen trigger row (where one exists) disappear, grey out, or silently stop firing while remaining visible? Untested — see community-management-notifications.md §16, which flagged this exact gap
   │
   ▼
Existing data  — TO BE CONFIRMED, and explicitly NOT assumed to be deleted — see §11
```

**Feature Enabled (the only half of this model with fresh live confirmation this pass):**

```
Feature Enabled
   │
   ▼
Feature available  — CONFIRMED: all 32 features observed enabled and reachable this pass
   │
   ▼
Permission evaluation  — CONFIRMED structurally (the feature's Privileges group exists and is configurable, per community-management-permissions.md)
   │
   ▼
User access  — CONFIRMED for Admin; not independently re-tested for other roles this pass
   │
   ▼
Feature actions  — CONFIRMED to exist as configurable Privileges-matrix rows; actual end-user exercise of most actions remains outside this pass's scope
   │
   ▼
Notifications  — CONFIRMED for the 7 features with a Notifications-screen trigger row (community-management-notifications.md §2); UNKNOWN/no-trigger-found for the other 25 features
```

**The instruction "do not assume that disabling a feature deletes existing data" is taken at face value: no assumption is made in either direction.** §11 documents this explicitly as unresolved for every feature examined.

---

## 4. Feature Settings vs. Permissions

**The worked example from the brief, evaluated against actual application structure:**

```
Feed = Enabled  (Feature Setting)
   +
User Role = Can Create Post  (PERM-FEED-02, Permission)
   =
Create Post available  — CONFIRMED as the expected composition, consistent with every prior pass's findings
```

**Now, Feed = Disabled + Permission = Can Create Post — what actually happens?** This exact combination was **not tested live** (Feed was never disabled this pass, consistent with the no-mutation policy). The only evidence available is structural: BR-001 states that disabling a Feature "removes the module from nav/composer/Privileges matrix" — i.e., the established finding is that the Feature Setting gates the Permission's very existence in the configuration UI, not merely its effect. If BR-001 is accurate, the question "does Permission override Feature Setting" is close to moot in the admin-configuration sense (there is no Privileges row left to hold a "Can Create Post" grant once Feed is disabled) — but **whether a role that already had `PERM-FEED-02` checked before the Feature was disabled retains that grant invisibly (and would regain the ability to post the instant the Feature is re-enabled) versus having the grant cleared outright** is a genuinely different, unanswered question. **Do not assume either answer. Status: TO BE CONFIRMED**, carried forward from BR-001's original structural-only confirmation.

**A concrete, freshly-observed case that sharpens this question — Content Approval:** this pass found the **Content Approval Feature toggle (Features screen, Moderation Features group) set to ON**, while the **separate "Enable Two Step Posting" toggle (Permissions screen, `ADMIN-PERM-02`)** has been observed **OFF in every pass to date** (Settings, Permissions, Notifications, and now this pass). This is a directly observed, real instance of two distinct control layers governing the same underlying workflow:

- **Feature Setting (Content Approval = On)**: makes the Content Approval *apparatus* exist — the `PERM-APPROVAL-01`/`02` Privileges-matrix group is configurable, and the Content Pending Approval admin screen exists and is reachable.
- **Permission-screen toggle (Enable Two Step Posting = Off)**: the actual community-wide *enforcement* switch — whether a new post is actually routed through that apparatus.

**This is the clearest confirmed answer this knowledge base has to "does the Feature Setting or the Permission win": neither wins over the other, because they are not in conflict — they answer different questions ("does the capability exist" vs. "is the capability currently active").** This is stated as a genuine finding (CM-FEATURE-001, §20), not a resolution of the more general Feed/Post hypothetical above, which remains open.

**Decision logic, stated only as far as evidence supports:**

```
Is the Feature enabled?
   NO  → the Permission (if it still exists in configuration at all) has no effect — TO BE CONFIRMED whether the underlying grant is cleared or merely dormant
   YES → does a further Permission-screen-level enforcement toggle exist for this specific capability (as with Two-Step Posting)?
      YES → the enforcement toggle's state determines actual behavior (CONFIRMED pattern, Content Approval)
      NO  → the Role's Privileges-matrix grant directly determines behavior (CONFIRMED pattern, e.g. Feed Post)
```

---

## 5. Feature Settings vs. Community Settings

| Layer | Example | Scope | Controls | Affects |
|---|---|---|---|---|
| Community Setting | Content Visibility | Community | Who can view content (non-member/anonymous gate) | Users (all, including non-members) |
| Feature Setting | Feed = Enabled | Feature | Whether the Feed module exists at all | Feed (and everything downstream of it) |
| Permission | Create Post (`PERM-FEED-02`) | Role | Whether a specific Role can perform a specific action | The Role's members |
| Restriction | Cannot Send Messages to (`REST-03`) | User pair | A peer-to-peer block on a specific interaction | The specific restricted pair |
| Notification Setting | General Posts (Email toggle) | Notification | Whether/how a notification is generated and delivered | The eligible recipient |

**How both Community Setting and Feature Setting affect the user's experience, using the brief's own example:** Content Visibility (Community Setting) governs whether a **non-member or logged-out visitor** can see Feed content at all — it operates *before* the user is even meaningfully "in" the Feed experience. Feed Enabled/Disabled (Feature Setting) governs whether Feed **exists as a module in this community at all**, for anyone, member or not. A community could theoretically have Feed enabled but Content Visibility set to hide content from non-members (members see it, non-members don't) — or Feed disabled entirely, in which case Content Visibility's setting is moot because there is no Feed to apply it to. This confirms Feature Setting sits **structurally above** Community Setting in the access chain for any one feature, consistent with the Application Layers table already in `CLAUDE.md`.

---

## 6. Feature Settings vs. Notifications

| Feature | Feature Enabled → Notifications | Feature Disabled → What happens to existing notification triggers? |
|---|---|---|
| Feed | CONFIRMED: "General Posts" trigger fires (per `community-management-notifications.md` §5) | TO BE CONFIRMED — not tested; INFERRED (by BR-001 pattern) that the trigger row disappears from the Notifications screen, but whether already-in-flight notifications for existing content stop rendering in `/notification` is UNKNOWN |
| Events | CONFIRMED: "Events" trigger fires | TO BE CONFIRMED / INFERRED, same pattern |
| Courses | **No Notifications-screen trigger row exists for Courses at all**, regardless of enabled state (already flagged as a gap in `community-management-notifications.md` §14/§16) | Not applicable — there was nothing to disable in the first place |
| Offers | **No Notifications-screen trigger row exists for Offers** | Not applicable, same reasoning |
| Career Opportunities / Companies and Services / Fundraising Initiatives / Polls and Surveys / Ask and Offer Help | CONFIRMED: each has its own trigger row, all observed ON | TO BE CONFIRMED / INFERRED, same pattern as Feed/Events |
| Content Approval | See §4 above — the Feature toggle and the enforcement toggle are separate; no dedicated Notifications-screen row was found for Content Approval events either (`community-management-notifications.md` §10) | TO BE CONFIRMED |
| Newsletter, Spaces, Media Center, Directory, Analytics, Member Following, Website Builder, Monetization, In-App Messaging, Huddle, Webinar, and all Community/Invitation-group features | **No Notifications-screen trigger row exists for any of these** | Not applicable — consistent with the already-documented finding that only 7 of the 32 features have an admin-configurable notification trigger |

**No behavior is assumed for any "Disabled →" cell.** Every one is TO BE CONFIRMED or explicitly not-applicable, per instruction.

---

## 7. Feature Settings vs. Roles

**Decision matrix, built only from directly observed states (all features currently Enabled) plus the already-established Permissions-pass Privileges data:**

| Feature | Feature State | Role Permission | Expected Access | Status |
|---|---|---|---|---|
| Feed | Enabled (observed) | Viewer: Post unchecked (observed, Permissions pass) | No Create Post action for Viewer | OBSERVED (both halves independently confirmed in separate passes) |
| Feed | Enabled (observed) | Viewer: View checked (observed) | Viewer can view Feed | OBSERVED |
| Content Approval | Enabled (observed) | Viewer: "post without approval" checked, but Two-Step Posting community toggle is Off | The bypass grant is currently moot regardless of Viewer's Role Permission, because the community-wide enforcement toggle is off (see §4) | OBSERVED (a genuine three-way interaction: Feature On + Permission checked + enforcement-toggle Off) |
| Feed | **Hypothetically Disabled (not tested)** | Viewer: Post checked (hypothetical) | TO BE CONFIRMED — does a Feature-level disable override an already-granted Permission, per §4's open question | TO BE CONFIRMED |
| Any of the 25 features with no dedicated Notifications trigger | Enabled (observed) | Role holds the feature's View permission | User can access the feature's content, but will not receive an admin-configured notification about new activity in it (no trigger exists) | OBSERVED (absence of trigger) / INFERRED (that this results in no notification, since nothing was found to generate one) |

**The single confirmed cross-cutting fact from this table:** Feature state and Role Permission are evaluated as **independent, additively-required conditions** in every case actually observed (both must be favorable for the corresponding action) — but no case observed this pass or any prior pass tested what happens when they are set in *conflict* with each other (Feature off, Permission on). That specific combination remains untested end-to-end anywhere in this knowledge base.

---

## 8. Feature Settings vs. User Restrictions

**Worked example, using Messaging (the one case with a confirmed Restriction dimension, `REST-03`):**

```
Messaging Enabled  (Feature Setting — In-App Messaging, observed ON)
   │
   ▼
User Role Can Send Messages  (PERM-MSG-01, Permission — role-configurable, not independently re-checked this pass)
   │
   ▼
User Has "Cannot Send Messages to [Role B]" Restriction  (REST-03, Restriction — configured per role-pair)
   │
   ▼
Final Access  — TO BE CONFIRMED, per the same unresolved precedence question already logged in community-management-permissions.md §13/§18 (CM-PERM-007): does the Restriction override the Permission for that specific target, or could a Restriction ever be superseded? No new evidence was gathered this pass to resolve it.
```

**This section does not introduce a new precedence question — it confirms the existing one (`CM-PERM-007`) is the same question, now additionally gated by a third layer (Feature Setting) at the top of the chain.** The three-layer combination (Feature Enabled + Permission Enabled + Restriction Enabled) was never tested together in any pass. **Explicitly documented as unknown, not assumed.**

---

## 9. Feature Settings and Navigation

**Directly observed this pass, live:**

| Feature | Nav Placement (Web, observed) | Notes |
|---|---|---|
| Feed (renamed "Wellness Feed") | Top nav bar (icon + label) | Renamed label appears here |
| Directory | Top nav bar (icon + label) | |
| Events | Top nav bar (icon + label) | |
| Courses, Newsletter, Career Opportunities, Company Directory and Services, Fundraising Initiatives, Media Center, Spaces, Offers | "More" dropdown (top nav) | Renamed labels ("Fitness Courses," "Health Newsletter," "Job Opportunity") appear here too, confirmed live |
| Webinar | A dedicated top-bar action button, separate from "More" | Distinct pattern from every other feature |
| Invitations | A dedicated top-bar "Invite" button | Also distinct |
| Analytics, Polls and Surveys, Member Following, Website Builder, Ask and Offer Help, Huddle, Monetization | **Absent from both the top nav bar and the "More" dropdown**, despite being Enabled | **This is the pass's clearest navigation finding: Feature-enabled state and top-nav/More-dropdown presence are NOT 1:1.** These features are presumably reachable some other way (a Space, a dedicated admin screen, a profile-area link) not mapped in this pass. |
| Community Welcome Message, Community Guidelines and Expectations, Community Questions and Interests, Community Feedback Center | Not applicable — content surfaces embedded elsewhere (onboarding, a welcome banner), not standalone nav destinations | |
| Report Content, Content Approval, Applications, Referrals | Admin-only Community Management sub-screens, not member-facing nav at all | |

**Mobile/Tablet nav:** **not tested this pass** — all observation was in the web desktop client. Whether the same features that are absent from the web "More" dropdown appear in a mobile-specific navigation surface is **UNKNOWN.**

**Dashboard/Home, Admin menu, User menu:** not separately audited feature-by-feature this pass; the Community Management sidebar itself (admin menu) lists every feature's configuration screen regardless of that feature's own enabled state (i.e., the *admin's* ability to configure a feature is not gated by that feature being enabled — INFERRED from the fact all 32 configuration rows remained visible and clickable throughout this pass, none hidden).

**Feature State → Menu Visibility → Page Accessibility → Action Availability**, as a model: only the first arrow (Feature State → Menu Visibility, for the subset of features that DO appear in nav) has a directly observed baseline (all-enabled, all-visible-where-they-appear-at-all). The disabled-state half of this model, and the Page Accessibility / Action Availability stages, are addressed in §10 and remain untested.

---

## 10. Feature Settings and Direct Access

**Not tested this pass — no feature was disabled, so there was no disabled feature's URL to attempt.** Every outcome below is a hypothesis category from the brief, listed so the gap is visible rather than silently skipped:

| Access method | Outcome when targeting a disabled feature | Status |
|---|---|---|
| Direct URL | Redirect / Access denied / Not found / Disabled page / Login page / Community home — any of these is plausible; none confirmed | UNKNOWN |
| Bookmark | Same mechanism as Direct URL, presumably | UNKNOWN |
| Shared link | Same mechanism as Direct URL, presumably | UNKNOWN |
| Notification link | Relevant only for the 7 features with a notification trigger — if a notification was generated before the feature was disabled, does its link still work afterward? | UNKNOWN |
| Browser history | Same mechanism as Direct URL, presumably | UNKNOWN |
| API request | Not observable from browser-only QA testing this pass (no network-level testing performed, consistent with the same gap noted in `community-management-permissions.md` §25) | UNKNOWN |

**This entire section is the clearest, single most valuable candidate for a dedicated follow-up test** (see §30): disable one low-traffic feature in an isolated test community, then attempt every access method above and record the actual result.

---

## 11. Feature Settings and Existing Data

**Not tested this pass, for any feature.** The instruction "do not invent answers" is taken literally — no claim is made about data preservation, hiding, inaccessibility, admin access, direct-link access, or re-enable behavior for Feed, Events, Courses, Newsletter, Offers, or any other feature. Every one of the brief's specific questions is recorded as open:

| Question | Status |
|---|---|
| Is existing data preserved when a feature is disabled? | UNKNOWN |
| Is it hidden (still exists, not rendered)? | UNKNOWN |
| Is it inaccessible (exists, cannot be reached by anyone)? | UNKNOWN |
| Can admins still access it (e.g., via the Community Management console) while the feature is disabled? | UNKNOWN |
| Can users still access it through direct links while the feature is disabled? | UNKNOWN (ties directly to §10) |
| Can the feature be re-enabled later, and does existing data reappear unchanged? | UNKNOWN |

**This is flagged as the highest-stakes unknown in this entire file** — a wrong assumption here (e.g., assuming disabling a feature is non-destructive when it is not, or vice versa) could materially mislead a product owner or a QA engineer designing regression tests. It is deliberately left blank rather than filled with a plausible-sounding guess.

---

## 12. Feature Settings and Permission Groups

| Feature | Feature Setting | Related Permission Group | Permissions (IDs, per `roles-permissions-map.md` §3) |
|---|---|---|---|
| Feed | Feed = Enabled | Feed | `PERM-FEED-01` View, `02` Post, `03` Add "Likes", `04` Add/View "Comments", `05` Share, `06` Filter |
| Directory | Directory = Enabled | Directory | `PERM-DIRECTOR-01` View, `02` Basic Search, `03` Advanced Search |
| Events | Events = Enabled | Events | `PERM-EVENTS-01` View, `02` Post, `03` Register (RSVP), `04` View Going/Interested/Invited |
| Spaces | Spaces = Enabled | Spaces | `PERM-SPACES-01` Pin to Menu, `02` View, `03` Create |
| In-App Messaging | In-App Messaging = Enabled | In-App Messaging | `PERM-MSG-01` Send/Receive Messages |
| Media Center | Media Center = Enabled | Media Center | `PERM-MEDIA-01` Add/Edit, `02` View Admin Collection, `03` Pin Community Collection, `04` View Community Collection, `05` Download/Access/Click |
| Analytics | Analytics = Enabled | Analytics | `PERM-ANALYTIC-01` View/Access |
| Career Opportunities | Career Opportunities = Enabled | Career Opportunities | `PERM-CAREER-01` View, `02` Post, `03` Apply |
| Company Directory and Services | Company Directory and Services = Enabled | Company Directory and Services | `PERM-COMPANY-01` View, `02` Post |
| Fundraising Initiatives | Fundraising Initiatives = Enabled | Fundraising Initiatives | `PERM-FUND-01` View, `02` Post |
| Invitations | Invitations = Enabled | Invitations | `PERM-INVITATI-01` Send Invitations |
| Referrals | Referrals = Enabled | Referrals | `PERM-REFERRAL-01` Send, `02` View/Approve/Decline |
| Applications | Applications = Enabled | Applications | `PERM-APPLICAT-01` View/Accept/Decline |
| Report Content | Report Content = Enabled | Report Content | `PERM-REPORT-01` View/Access, `02` Report, `03` Hide |
| Profiles | (No dedicated Feature Settings row was found for "Profiles" as such — Profile is a platform-layer concept, per `CLAUDE.md` §Product Architecture) | Profiles | `PERM-PROFILES-01` Edit |
| Content Approval | Content Approval = Enabled | Content Approval | `PERM-APPROVAL-01` Post without approval, `02` Access approval tool |
| Huddle | Huddle = Enabled | Huddle | `PERM-HUDDLE-01` Create, `02` Join |
| Webinar | Webinar = Enabled | Webinar | `PERM-WEBINAR-01` Create Live, `02` Join Live |
| Courses | Courses = Enabled | Courses | `PERM-COURSES-01` View, `02` Create |
| Newsletter | Newsletter = Enabled | Newsletter | `PERM-NEWSLETT-01` Create, `02` View |
| Member Following | Member Following = Enabled | Member Following | `PERM-FOLLOW-01` View follow stats, `02` Follow members |
| Offers | Offers = Enabled | Offers | `PERM-OFFERS-01` View offer, `02` Create/Edit offers |
| Website Builder | Website Builder = Enabled | Website Builder | `PERM-WEB-01` Create Website |
| Community Welcome Message | Community Welcome Message = Enabled | Community Welcome Message | `PERM-CWM-01` View, `02` Create/Edit |
| Community Guidelines and Expectations | Community Guidelines and Expectations = Enabled | Community Guidelines and Expectations | `PERM-CGE-01` View, `02` Create/Edit |
| Community Questions and Interests | Community Questions and Interests = Enabled | Community Questions and Interests | `PERM-CQI-01` View, `02` Create/Edit |
| Community Feedback Center | Community Feedback Center = Enabled | Community Feedback Center | `PERM-FEEDBACK-01` Send Feedback, `02` View/Respond |
| Bulk Invite | Bulk Invite = Enabled | Bulk Invite | `PERM-BULK-01` Use Profile Builder & Invitation Tool |
| Polls and Surveys | Polls and Surveys = Enabled | Polls and Surveys | `PERM-POLLS-01` Create, `02` View/Respond |
| Ask and Offer Help | Ask and Offer Help = Enabled | Ask and Offer Help | `PERM-AOH-01..10` (5 View/Post pairs) |
| Automated Content Moderation | Automated Content Moderation = Enabled | **None found** | No corresponding Privileges-matrix group exists — this feature appears to be a system-level toggle with no per-role configuration |
| Branded Emails | Branded Emails = Enabled | **None found** | Same as above — no corresponding Privileges-matrix group |
| Monetization | Monetization = Enabled | **None found as a distinct group** | Governed instead through Connect Stripe/Membership Plans/Identity Verification, none of which are Privileges-matrix rows |

**Every Feature-to-Permission-group mapping above matches 1:1 by name**, with three explicit exceptions (Automated Content Moderation, Branded Emails, Monetization) that have no corresponding Privileges-matrix group at all — a genuine structural finding, not an oversight in this table.

---

## 13. Feature Settings Inventory — Verification Against the Brief's List

The brief asked to verify, not assume, where each of the following is actually configured:

| Area | Actually configured via Feature Settings? |
|---|---|
| Feed | Yes — Feature Settings (Popular) |
| Directory | Yes — Feature Settings (Popular) |
| Events | Yes — Feature Settings (Popular) |
| Spaces / Groups | Yes — Feature Settings (Popular, as "Spaces") |
| Messaging | Yes — Feature Settings (Popular, as "In-App Messaging") |
| Media Center | Yes — Feature Settings (Popular) |
| Analytics | Yes — Feature Settings (Popular) |
| Career Opportunities | Yes — Feature Settings (Popular, currently renamed "Job Opportunity") |
| Company & Services | Yes — Feature Settings (Popular, as "Company Directory and Services") |
| Fundraising | Yes — Feature Settings (Popular, as "Fundraising Initiatives") |
| Invitations | Yes — Feature Settings (Invitation group) |
| Referrals | Yes — Feature Settings (Invitation group) |
| Applications | Yes — Feature Settings (Invitation group) |
| Reports | Yes — Feature Settings (Moderation group, as "Report Content"); **Automated Content Moderation** is a separate, related Moderation-group toggle |
| Profiles | **No** — Profile is not a Feature Settings row at all; it is a platform-layer concept (per `CLAUDE.md` §Product Architecture) with its own `PERM-PROFILES-01` Privileges-matrix entry but no enable/disable switch found here |
| Content Approval | Yes — Feature Settings (Moderation group); **note the separate `ADMIN-PERM-02` "Enable Two Step Posting" enforcement toggle on the Permissions screen — see §4** |
| Huddle | Yes — Feature Settings (Popular) |
| Courses | Yes — Feature Settings (Popular, currently renamed "Fitness Courses") |
| Newsletter | Yes — Feature Settings (Popular, currently renamed "Health Newsletter") |
| Member Following | Yes — Feature Settings (Popular) |
| Offers | Yes — Feature Settings (Popular) |
| Website Builder | Yes — Feature Settings (Popular) |

**The only item on the brief's checklist that is NOT controlled from Feature Settings is Profiles** — confirmed by direct inspection of all 32 rows, not assumed.

---

## 14. Feature Renaming

**Directly observed, live, via the rename (pencil) icon on a Popular Features card:**

A "Rename this Feature" modal opens with:
- Exact in-app text: **"Rename this feature (This change will apply only sidebar)"**
- A text input pre-filled with the feature's current display name (observed: "Wellness Feed")
- A checkbox: **"The changes will apply to all spaces."**
- Cancel / Rename buttons

**This directly answers the brief's core question: renaming changes the UI label only, explicitly scoped to "sidebar" navigation — it is NOT a business/entity rename and NOT a URL/route change.** The in-app text is unambiguous on this point. — VERIFIED 2026-08-25 (exact modal text captured; the actual Rename action was not submitted, per the no-mutation policy — Cancel was clicked instead)

**Where the new name appears, confirmed live (using the community's pre-existing renames — Feed→"Wellness Feed", Courses→"Fitness Courses", Newsletter→"Health Newsletter", Career Opportunities→"Job Opportunity"):**

| Surface | Renamed label appears? | Status |
|---|---|---|
| Features screen card header | Yes | OBSERVED |
| Top navigation bar | Yes ("Wellness Feed" appears as the top-nav Feed icon's label) | OBSERVED |
| "More" dropdown | Yes ("Fitness Courses," "Health Newsletter," "Job Opportunity" all appear renamed) | OBSERVED |
| Page title | Not independently checked this pass | UNKNOWN |
| Buttons / Labels elsewhere in the app (e.g., a "Create Post" button referencing "Feed") | Not independently checked this pass | UNKNOWN |
| Notifications (e.g., "posted a new Update" — does it reference the renamed label?) | Not independently checked — the live `/notification` inbox entries captured in the Notifications pass predate this pass's rename inspection and were not re-examined for label consistency | UNKNOWN |
| Emails | Not observed — no live email was inspected in any pass to date | UNKNOWN |
| Admin screens (beyond the Features screen itself) | Not independently checked | UNKNOWN |
| Mobile / Tablet | Not tested — this pass was web-only | UNKNOWN |
| Search | Not tested | UNKNOWN |
| Breadcrumbs | No breadcrumb UI was observed anywhere in this application in any pass to date | UNKNOWN / possibly not applicable |
| URLs | **INFERRED to be unaffected**, based on the modal's own "sidebar" scoping language, but not independently verified by attempting to navigate to Feed's URL and checking whether it reflects "wellness-feed" or remains a generic "feed" path | TO BE CONFIRMED |

**The per-Space override checkbox is itself a major architectural discovery, independent of the renaming question:** this is the **first directly-confirmed, concrete instance** of the per-Space customization mechanism that every "Global Setting… Spaces can still be customized" banner has referenced since the very first Community Management pass, without a located mechanism — until now. For **this specific setting** (feature rename), the override is an explicit checkbox presented at the point of the setting itself ("The changes will apply to all spaces"), not a separate per-Space configuration screen. **Whether this same in-line-checkbox pattern is how every other "Global Setting" banner's override actually works (Settings, Permissions, Notifications), or whether feature renaming is a special case with its own unique mechanism, is NOT confirmed** — this finding resolves the mechanism for renaming specifically, and is offered as a strong new lead for the still-open general Space-override question, not as a resolution of it. **TO BE CONFIRMED (general case); VERIFIED 2026-08-25 (this specific case).**

**Only Popular Features can be renamed** (§2) — Community, Moderation, and Invitation Features have no rename control at all, confirmed by the absence of a pencil icon on any of their cards.

---

## 15. Feature Setting Change Impact

Since no feature was actually toggled this pass, this table records the **expected/hypothesized** downstream effects (drawing on the structural BR-001 pattern and the cross-references already established in prior passes), explicitly distinguishing them from confirmed effects.

| Feature | Setting Change | UI Impact | Permission Impact | Role Impact | Notification Impact | Data Impact | Workflow Impact | Status |
|---|---|---|---|---|---|---|---|---|
| Feed | Enabled → Disabled | INFERRED: nav item and composer disappear (BR-001) | INFERRED: Feed Privileges group disappears from Set Permissions | No direct role impact — roles persist, only their Feed-specific grants become moot | TO BE CONFIRMED: "General Posts" trigger row presumably disappears from Notifications screen | **UNKNOWN — not tested (§11)** | INFERRED: Create Post, Two-Step Posting, and all downstream Feed workflows become unreachable | TO BE CONFIRMED (structural inference only, BR-001) |
| Events | Enabled → Disabled | INFERRED, same pattern | INFERRED, same pattern | Same | TO BE CONFIRMED, same pattern | UNKNOWN | INFERRED: RSVP workflow unreachable | TO BE CONFIRMED |
| Content Approval | Enabled → Disabled | UNKNOWN — untested; unlike Feed, no prior pass established even a structural baseline for this specific feature | UNKNOWN whether `PERM-APPROVAL-01/02` disappear from Set Permissions | Same | Not applicable — no dedicated trigger row was ever found for Content Approval events | UNKNOWN | UNKNOWN whether this also forces "Enable Two Step Posting" off, or leaves it in an orphaned On state | UNKNOWN |
| Courses / Offers / Newsletter / any feature with no Notifications trigger row | Enabled → Disabled | INFERRED, BR-001 pattern | INFERRED, BR-001 pattern | Same | Not applicable — nothing to disable | UNKNOWN | INFERRED | TO BE CONFIRMED |

**No row in this table should be read as confirmed behavior.** It is included because the brief explicitly requested it, with every cell honestly marked to its actual evidence level.

---

## 16. Feature Dependency Map

Full table lives in the new dedicated file: [`../architecture/feature-dependency-map.md`](../architecture/feature-dependency-map.md) — not duplicated here, per the no-duplication rule.

---

## 17. Feature Decision Model (Reusable)

```
Is Community Available?  (platform Billing not expired, community accessible — CONFIRMED as a real gate, BR-017)
   │
   ▼ YES
Is Feature Enabled?  (Community Management -> Features — CONFIRMED as a real gate, BR-001, though the disabled-state specifics remain TO BE CONFIRMED per this file)
   │
   ▼ YES
Does User Have Required Role?  (Role assignment — CONFIRMED structurally)
   │
   ▼ YES
Does Role Have Permission?  (Set Permissions Privileges-matrix grant — CONFIRMED structurally)
   │
   ▼ YES
Does User Have Restriction?  (Set Restrictions — CONFIRMED to exist; precedence vs. Permission is TO BE CONFIRMED, CM-PERM-007)
   │
   ▼ NO (no blocking Restriction)
Is Additional Business Rule Applicable?  (e.g., Two-Step Posting's enforcement toggle — CONFIRMED to exist as a real, independent gate, per §4)
   │
   ▼ YES / NO
Final Feature Access
```

**Labeled explicitly: this model is CONCEPTUAL.** Every individual gate in the chain is independently CONFIRMED/OBSERVED to exist as a real control somewhere in the application. What is **not confirmed** is that the application evaluates them in exactly this sequence, or that a failure at any one gate short-circuits evaluation of the rest rather than, e.g., generating a partial or degraded result. This mirrors the identical caveat already stated for the Permission Decision Logic model in `community-management-permissions.md` §22 and the notification visibility chain in `community-management-notifications.md` §15 — this file adds the Feature-Enabled gate at the top, which those two models did not include explicitly.

---

## 18. Feature Settings + Feed Example (Dependency Architecture Only)

Per instruction, this establishes the dependency architecture only — the detailed Create Post functionality itself is explicitly **not** documented yet.

```
Feed Enabled/Disabled  (Feature Setting — CONFIRMED to exist, currently Enabled)
   │
   ▼
Feed Visibility  (Community Setting: Content Visibility — CONFIRMED to exist, governs non-member access)
   │
   ▼
Role  (CONFIRMED — Admin/Moderator/Contributor/Viewer/custom)
   │
   ▼
Feed Permissions  (PERM-FEED-01..06 — CONFIRMED to exist, per-role configurable)
   │
   ▼
User Restrictions  (No Feed-specific Restriction dimension was found — the 6 REST-NN rows target Profile/Resume/Messages/Calendly/Email/Phone, none of which is "Feed" itself; TO BE CONFIRMED whether any Restriction indirectly touches Feed, e.g. via a blocked user's posts)
   │
   ▼
Create Post  (PERM-FEED-02 — CONFIRMED to exist as a gate; the feature's own detailed workflow is out of scope for this pass)
   │
   ▼
Post Type  (Not independently investigated this pass — e.g., whether "Post Type" distinguishes text/image/video/poll is UNKNOWN)
   │
   ▼
Content Approval  (PERM-APPROVAL-01/02 + the "Enable Two Step Posting" enforcement toggle — CONFIRMED to exist as a distinct, independently-configured gate, per §4/§7 of community-management-permissions.md)
   │
   ▼
Post Visibility  (Not independently investigated this pass beyond the general Content Visibility Community Setting already covered above)
   │
   ▼
Like / Comment / Share / View  (PERM-FEED-03/04/05/01 — CONFIRMED to exist as Privileges-matrix gates; no notification was confirmed to exist for Like/Comment/Share specifically, per community-management-notifications.md §6-8)
   │
   ▼
Notifications  (General Posts trigger — CONFIRMED to exist and fire for Post Created; Like/Comment/Share notifications remain an open negative finding)
   │
   ▼
Moderation  (Report Content, PERM-REPORT-01/02/03 — CONFIRMED to exist as a downstream gate on any Feed content)
```

---

## 19. Feature Settings + Other Major Modules

**Events:**
```
Feature Setting (Events = Enabled, CONFIRMED)
   → Events (module exists)
   → Event Permissions (PERM-EVENTS-01..04, CONFIRMED to exist)
   → RSVP (PERM-EVENTS-03, CONFIRMED to exist as a gate; actual RSVP notification/confirmation behavior UNKNOWN, per community-management-notifications.md §11)
   → Notifications (the "Events" trigger row, CONFIRMED to exist and fire for Event Created)
```

**Courses:**
```
Feature Setting (Courses = Enabled, renamed "Fitness Courses" in this community, CONFIRMED)
   → Courses (module exists)
   → Course Permissions (PERM-COURSES-01 View, 02 Create, CONFIRMED to exist)
   → Course Visibility — no dedicated Course-specific visibility Setting was found distinct from the general Content Visibility Community Setting; TO BE CONFIRMED whether one exists
   → Notifications — CONFIRMED absent (no Notifications-screen trigger row for Courses, per community-management-notifications.md §14/§16)
```

**Newsletter:**
```
Feature Setting (Newsletter = Enabled, renamed "Health Newsletter" in this community, CONFIRMED)
   → Newsletter (module exists)
   → Subscribers (Subscriber list, CONFIRMED structurally distinct from community membership, BR-021)
   → Newsletter Permissions (PERM-NEWSLETT-01 Create, 02 View, CONFIRMED to exist)
   → Email (Newsletter Email is CONFIRMED structurally distinct from Application Notification Email, per community-management-notifications.md §22)
```

**Offers:**
```
Feature Setting (Offers = Enabled, marked "New" in the More dropdown, CONFIRMED)
   → Offers (module exists)
   → Offer Permissions (PERM-OFFERS-01 View, 02 Create/Edit, CONFIRMED to exist)
   → Monetization (Monetization is itself a separate Feature Setting, CONFIRMED to exist as a distinct toggle; the exact Offers-to-Monetization-feature relationship is UNKNOWN — not established as a formal dependency in any pass)
   → Stripe (Connect Stripe is CONFIRMED as a prerequisite for Membership Plans generally, module-dependency-map.md row 32; whether Offers specifically requires it was flagged UNKNOWN in community-management-notifications.md §23 and remains UNKNOWN here)
   → Purchase (UNKNOWN mechanics, per community-management-permissions.md §19 and community-management-notifications.md §23 — this module has not been navigated into in any pass to date)
   → Notifications — CONFIRMED absent (no Notifications-screen trigger row for Offers)
```

**Messaging:**
```
Feature Setting (In-App Messaging = Enabled, CONFIRMED)
   → Messaging Permissions (PERM-MSG-01 Send/Receive, CONFIRMED to exist as a single combined checkbox — not split into Send vs. Receive, per community-management-permissions.md §13)
   → User Restrictions (REST-03 Cannot Send Messages to, CONFIRMED to exist; precedence vs. the Permission above is TO BE CONFIRMED, CM-PERM-007)
   → Notifications (entirely per-user Notification Preferences, CONFIRMED structurally distinct from admin-configured Notifications, per community-management-notifications.md §12)
```

**Only relationships already directly supported by a prior pass's confirmed finding, or by this pass's own direct observation, are included above** — no new relationship was invented to fill out the requested structure.

---

## 20. Business Rules (`CM-FEATURE-NNN`)

| Rule ID | Feature | Condition | Expected Result | Affected Modules | Source | Status |
|---|---|---|---|---|---|---|
| CM-FEATURE-001 | Content Approval (Feature) vs. Enable Two Step Posting (Permission-screen toggle) | Content Approval Feature = On; Enable Two Step Posting = Off | The Content Approval apparatus (Privileges group, admin screen) exists and is configurable, but is not actively enforced on new posts — two independent layers, neither overriding the other | Feed, Content Pending Approval, Roles & Permissions | Live UI, both screens directly observed in the same pass | VERIFIED 2026-08-25 |
| CM-FEATURE-002 | Feature renaming (Popular Features group only) | Admin clicks the rename (pencil) icon and enters a new label | The change applies to the sidebar/navigation label only ("This change will apply only sidebar," exact in-app text) — not a business-entity rename, not a URL/route change | Navigation, Features screen | Live UI, rename modal text captured verbatim | VERIFIED 2026-08-25 |
| CM-FEATURE-003 | Feature renaming — per-Space override | The rename modal presents a checkbox: "The changes will apply to all spaces" | This is the first directly-confirmed instance of the long-referenced per-Space override mechanism ("Global Setting… Spaces can still be customized") — for this specific setting, an inline checkbox rather than a separate per-Space screen | Spaces, all four "Global Setting" screens by analogy (not confirmed for the others) | Live UI, rename modal | VERIFIED 2026-08-25 (this specific case) / TO BE CONFIRMED (whether other Global Setting banners use the same mechanism) |
| CM-FEATURE-004 | Only Popular Features can be renamed | Community, Moderation, and Invitation Features groups have no rename (pencil) icon on any card | Renaming is exclusive to the 20 Popular Features | Features screen | Live UI, direct inspection of all 32 feature cards | VERIFIED 2026-08-25 |
| CM-FEATURE-005 | Feature-enabled state does not guarantee top-nav or "More" dropdown presence | Analytics, Polls and Surveys, Member Following, Website Builder, Ask and Offer Help, Huddle, and Monetization are all Enabled but absent from both the top nav bar and the "More" dropdown | Nav placement is a separate, feature-specific configuration from the enable/disable toggle itself | Navigation (web) | Live UI, direct comparison of the Features screen (all-enabled) against the top nav + More dropdown contents | VERIFIED 2026-08-25 |
| CM-FEATURE-006 | Three features (Automated Content Moderation, Branded Emails, Monetization) have no corresponding Privileges-matrix group | Cross-referenced against `roles-permissions-map.md` §3's full 32-group list | These three appear to be system-level or admin-configured-elsewhere toggles rather than role-configurable features | Roles & Permissions, Community Management → Features | Cross-reference, this pass | VERIFIED 2026-08-25 (absence confirmed by direct comparison) |
| CM-FEATURE-007 | Disabling a Feature's effect on already-granted Permissions, existing data, notifications, and direct URL access is unconfirmed for every feature in the application | No feature was disabled in this pass, or in any prior pass, consistent with the established no-mutation testing policy | A dedicated controlled test (ideally in an isolated test community) is required before any of these can move from TO BE CONFIRMED to VERIFIED | All 32 features | Absence of evidence, this pass and all prior passes | TO BE CONFIRMED — this rule documents a gap, not a behavior |

---

## 21. Knowledge Graph

New Mermaid diagrams added to [`../architecture/knowledge-graph.md`](../architecture/knowledge-graph.md) §14 — not reproduced here, per the no-duplication rule. That section includes the generic CommunitySettings→FeatureSettings→Feature→Permission chain (per the brief's own example graph), a Feed-specific dependency graph matching §18 above, and a diagram illustrating the Content Approval Feature-vs-Permission finding (CM-FEATURE-001).

---

## 22. Feature Settings QA Impact (High-Level Categories)

| Category | What to design coverage for |
|---|---|
| Feature enabled / disabled | All 32 features, each independently — currently only the enabled state has any live baseline |
| Permission enabled / disabled | Cross-product with Feature state — the Feed/Content-Approval double-gate pattern (§4) means this must be tested per feature, not assumed uniform |
| Role variations | Admin vs. Moderator vs. Contributor vs. Viewer vs. custom — for each feature's enable/disable interaction with that role's existing Permissions |
| Restrictions | Messaging (`REST-03`) is the clearest test case for the three-layer Feature+Permission+Restriction interaction (§8) — entirely untested |
| Logged-in / logged-out | Relevant to whether a disabled feature's direct URL behaves differently pre- vs. post-authentication |
| Member / non-member | Compounds with Community Settings (Content Visibility) — a non-member hitting a disabled feature's URL may hit a different gate than a member would |
| Admin / Moderator | Whether Admin retains configuration-screen access to a feature's settings even while it is disabled (Analytics-style "admin-only" features suggest yes, but untested for the disable case specifically) |
| UI visibility | The Hidden vs. Disabled vs. Access-Denied three-way distinction, unresolved here exactly as it was in the Permissions and Notifications passes |
| Navigation | Confirmed non-uniform placement (§9, CM-FEATURE-005) — every feature needs its own nav-location test, not a single assumed pattern |
| Direct URL | Entirely untested (§10) — the single highest-value gap to close |
| Shared links | Untested |
| Notification links | Relevant only to the 7 features with a trigger row; untested |
| Existing data | Entirely untested (§11) — the highest-stakes gap in this file |
| Re-enable behavior | Untested — does data/config reappear exactly as it was, or does re-enabling reset to defaults? |
| Mobile / Tablet / Web | This pass was web-only; mobile/tablet nav behavior for any feature state is entirely untested |
| Cross-module regression | Every feature disable should be checked against every module it's mapped to in `feature-dependency-map.md`, not just the feature's own screen |

---

## 23. Update the Knowledge Base

Covered by the companion edits made alongside this file: [`community-management.md`](community-management.md) §5, [`../architecture/module-dependency-map.md`](../architecture/module-dependency-map.md), [`../architecture/settings-dependency-map.md`](../architecture/settings-dependency-map.md), [`../architecture/roles-permissions-map.md`](../architecture/roles-permissions-map.md), [`../architecture/notification-architecture.md`](../architecture/notification-architecture.md), [`../architecture/knowledge-graph.md`](../architecture/knowledge-graph.md) §14, [`../business-rules/community-management-rules.md`](../business-rules/community-management-rules.md), [`../README.md`](../README.md), and [`../../CLAUDE.md`](../../CLAUDE.md) (new permanent rule, §24 below / Documentation Rules item 10). Not duplicated here.

---

## 24. Permanent Documentation Rule

**Added 2026-08-25, per explicit instruction, into `../../CLAUDE.md` Documentation Rules:** every feature from this point forward is checked against this twelve-layer chain before being documented:

```
Community Setting → Feature Setting → Role → Permission → Restriction → User Access
   → Feature Action → Business Rule → Notification → Admin/Moderation → Cross-Module Impact
```

This is the third such permanent chain added to this knowledge base (following the Permissions-pass chain and the Notifications-pass chain) and is the most complete version to date — it supersedes neither of the earlier two but is the one to apply going forward, since it names every layer both earlier chains named between them. See `../../CLAUDE.md` Documentation Rules item 10 for the canonical statement.

---

## Consolidated Unknown / TO BE CONFIRMED Register

1. Whether disabling a Feature clears an already-granted Permission outright, or leaves it dormant and restored on re-enable (§4, §15).
2. The full Feature-Disabled navigation/access chain — Hidden vs. Disabled vs. Access-Denied — untested for any feature (§9, §10).
3. Direct URL / bookmark / shared-link / notification-link behavior against a disabled feature — entirely untested (§10).
4. Existing-data behavior on disable/re-enable, for every feature — the highest-stakes open item in this file (§11).
5. Whether the per-Space override checkbox pattern found for feature renaming (CM-FEATURE-003) generalizes to the other "Global Setting" screens (Settings, Permissions, Notifications) or is unique to renaming.
6. Where the 7 features absent from both the top nav and "More" dropdown (Analytics, Polls and Surveys, Member Following, Website Builder, Ask and Offer Help, Huddle, Monetization) are actually reached by an end user (§9).
7. Whether renamed labels propagate to page titles, buttons, notifications, emails, and mobile/tablet surfaces — only the Features screen, top nav, and "More" dropdown were confirmed (§14).
8. Whether feature renaming affects the underlying URL/route — inferred not to, based on the modal's "sidebar" scoping language, but not independently tested (§14).
9. The Feature+Permission+Restriction three-layer interaction for Messaging — untested (§8).
10. Content Approval's own disable behavior — no prior pass ever established even a structural baseline for this specific feature the way BR-001 did for Feed (§15).
11. Whether Automated Content Moderation, Branded Emails, and Monetization — the three features with no Privileges-matrix group — are configured/gated some other way entirely (§12, CM-FEATURE-006).
12. API/access-control-level enforcement for disabled features — no network-level testing was performed (§10, §22).

---

## Recommended Next Documentation Step

Two candidates:

1. **A dedicated, controlled live test** — ideally in an isolated test community rather than the shared QA community used throughout this and prior passes — that actually disables one low-traffic feature (e.g., Polls and Surveys or Fundraising Initiatives, both confirmed absent from top nav already, minimizing collateral disruption) and walks through every question in §9, §10, and §11. This single test would resolve more open items in this file than any further static-UI reading, exactly as was true for the Two-Step Posting gap carried through the Permissions and Notifications passes.
2. **Per the fixed per-module analysis order** (now formally: Module → Settings → Permissions → Roles → Users → Features → Business Rules → Notifications → Admin/Moderation → Cross-Module Dependencies → Knowledge Graph → QA Impact, with Notifications and Features both completed out of strict order at explicit user request), **Roles** remains the next unstarted stage.

**Per the standing instruction, individual Feed functionality (the detailed Create Post feature itself) was explicitly NOT documented this pass** — only the dependency architecture around it (§18).

---

## Changelog

- **2026-08-25:** Initial creation. Full 24-section Community Management → Feature Settings deep dive. Key new findings: the exact 32-feature inventory across 4 groups (20 Popular, 4 Community, 3 Moderation, 5 Invitation), all currently enabled with no disabled feature available for passive observation; the rename mechanism's exact modal text, confirming renaming is UI-label-only and scoped to "sidebar," plus the first directly-confirmed instance anywhere in this knowledge base of the long-referenced per-Space override mechanism (a checkbox, not a separate screen); the Content Approval Feature-toggle vs. Two-Step-Posting-enforcement-toggle finding, the clearest confirmed example yet of Feature Setting and Permission operating as independent, non-conflicting layers; and the discovery that 7 enabled features are absent from both the top nav bar and the "More" dropdown, disproving any assumed 1:1 relationship between enabled state and nav visibility. Business rules `CM-FEATURE-001`–`007` added. The single largest and most explicitly flagged gap: no feature was disabled during this or any prior pass, so the entire disabled-state behavior model (existing data, direct access, permission persistence) remains TO BE CONFIRMED, with a dedicated controlled test recommended as the top next step.
