# Community Management → Settings — Deep Functional Analysis

**Parent:** [`../README.md`](../README.md) · [`community-management.md`](community-management.md) §2 · **Referenced by:** [`../architecture/settings-dependency-map.md`](../architecture/settings-dependency-map.md), [`../architecture/module-dependency-map.md`](../architecture/module-dependency-map.md), [`../architecture/knowledge-graph.md`](../architecture/knowledge-graph.md) §11, [`../business-rules/community-management-rules.md`](../business-rules/community-management-rules.md)

**Classification key (standard as of 2026-08-25 — see `../../CLAUDE.md` §Known Unknowns):** VERIFIED · USER_PROVIDED · INFERRED · UNKNOWN · NEEDS CONFIRMATION. This file is new material and uses this scheme throughout, not the legacy CONFIRMED/OBSERVED tags used in `community-management.md` and the other `architecture/*.md` files written before 2026-08-25 (bridge: VERIFIED≈OBSERVED, USER_PROVIDED≈CONFIRMED, NEEDS CONFIRMATION≈TO BE CONFIRMED).

**Live QA source:** `https://app.qa.networked.co/community-management/settings`, Wellness Warriors Community, observed 2026-08-25 as `june01_user01@yopmail.com` (Admin). Every VERIFIED item below was read directly from that screen's UI copy, tooltips, or conditional behavior; nothing was invented.

**Scope note:** "Settings" in this document means specifically the `Community Management → Settings` screen (5 controls). Its relationships to Identity Verification, Notifications, Monetization, Landing Page, and Website/Domain are analyzed only insofar as Settings *touches* them — those screens' own full internal detail is out of scope until their own turn in the module documentation order (see §21 note at the end of this file).

---

## 1. Module Overview

**Purpose (VERIFIED — exact in-app tooltip on the Settings screen header):** *"Select how people find and join your community, and define who can see its content."*

**Who can access it / administrator type:** Only an Admin-level role can reach and change Community Settings (carried forward from `community-management-rules.md` BR-026, itself OBSERVED). This session did not re-test with a non-Admin account, so the exact boundary — whether a custom role granted the relevant Community Management → Permissions capability could also reach this screen — is **NEEDS CONFIRMATION**, not re-verified this pass.

**What areas it controls:** exactly five things, each a single control on this one screen: community discoverability (Explore/search), content visibility (who can see shared content), the join process (open vs. approval), email collection from anonymous shared-link visitors, and left vertical-menu visibility. See §2–§6 below for each.

**What other modules depend on these settings:** Explore (platform-layer discovery), the Landing Page/Lock Screen, every Feature-registry content module insofar as "content visibility" is a blanket toggle (§3), Applications/Join Requests, Directory and other left-nav items (via vertical-menu visibility), and — indirectly — Subscriber records (via email collection). Full detail in §2–§7 and the dependency matrix in §16.

**What happens when a setting is changed — Global Setting banner (VERIFIED, exact text):** *"Global Setting: The settings chosen here are applied to all Spaces within the community. However, Spaces can still be customized to meet their unique needs."* This confirms (again) that these are community-wide defaults with an unlocated per-Space override screen — still **NEEDS CONFIRMATION** where that override lives (open since the original architecture pass).

**Does a change affect existing users, new users, or both?** This is not stated in one place by the app; it must be reasoned per-setting (INFERRED unless noted otherwise):
- **Community Discovery** and **Content Visibility** are ongoing rendering rules — every visitor, new or existing, is evaluated against the *current* value every time they access the community. They are not "grandfathered." (INFERRED — not tested by toggling and confirming an existing member's access is unaffected, but the settings read as live gates, not one-time checks.)
- **Join Process** only matters at the moment someone attempts to join — changing it does not retroactively affect people who already joined under the old rule. (INFERRED)
- **Email Collection** and **Vertical Menu Visibility** are also live, per-visit rules with no persistence for a given anonymous visitor. (INFERRED)

---

## 2. Setting: Community Discovery — "Who can discover this community?"

| Attribute | Value |
|---|---|
| Setting Type | Single-select, 2 radio options |
| Options | Internet Users (Recommended) · Only Community Members |
| Default | UI marks "Internet Users" "(Recommended)"; whether this is the actual system default on brand-new community creation (vs. merely the suggested choice) is **NEEDS CONFIRMATION** |
| Current live value (Wellness Warriors) | Internet Users — VERIFIED, observed 2026-08-25 |
| Who can change it | Admin-level role (BR-026) |
| What it controls | Whether the community's existence is surfaced through platform-level discovery (Explore/search) to people outside the community |
| Affected users | Anonymous/logged-out users and logged-in non-members (platform layer) — INFERRED |
| Affected modules | Explore (platform layer) — VERIFIED via tooltip framing; Community Profile card — INFERRED |
| Affected features | None in the Feature registry directly — INFERRED |
| UI impact | Community's card/listing appears or disappears from Explore search results — INFERRED (not independently re-verified this pass by toggling and checking Explore) |
| Workflow impact | Sits as the first gate in the Join Process workflow chain (§4) — a user must discover the community before they can join it | 
| Notification impact | None observed | UNKNOWN |
| Permission impact | None — this setting is not role-scoped for *visibility purposes* (only Admin can *change* it) | INFERRED |
| Security/visibility impact | This setting's entire purpose is visibility control | VERIFIED |
| Business rule | CM-SET-001 (§18) |
| Status | VERIFIED (mechanism and copy) / NEEDS CONFIRMATION (downstream Explore rendering not independently re-tested) |

**Analysis (per the specific questions asked):**

1. **What does each option mean?** "Internet Users" = *"Discoverable to Internet users."* "Only Community Members" = *"Discoverable only to community members."* Both VERIFIED, exact copy.
2. **Who can see the community?** With Internet Users, anyone; with Only Community Members, only people already inside it. INFERRED (this setting is framed as "discover," not "see" — see distinction in Q3).
3. **Who can find it?** Same population as Q2 — the app does not distinguish "seeing" from "finding" with two separate settings; discoverability is one toggle. NEEDS CONFIRMATION whether a non-indexed community is still reachable by a direct link (see Q7).
4. **Logged-out users:** under Internet Users, can discover the community exists (e.g., via Explore); whether they can then *view its content* is a **separate** setting (Content Visibility, §3) — VERIFIED as a distinct control since both fields have independent radio state.
5. **Logged-in users who are not members:** same discovery behavior as logged-out users; nothing in the copy scopes this setting to authentication state specifically. INFERRED.
6. **Existing members:** unaffected — they already have access regardless of this setting. INFERRED.
7. **Does this affect Community URL?** NEEDS CONFIRMATION / INFERRED: the direct URL (see §14, Domain) is presumed to always resolve regardless of discoverability — discoverability governs *appearing in search*, not *whether a known link works*. Not independently tested this pass by visiting a direct link as a fresh anonymous session.
8. **Does this affect Search/Explore?** Yes, directly — this is the described mechanism. VERIFIED (by description; Explore's own rendering not independently re-screenshotted this pass).
9. **Does this affect the Community Profile?** Plausible (the profile card is presumably what appears/disappears in Explore) — INFERRED, not separately confirmed.
10. **Does this affect Landing Page?** No — important distinction: the Landing Page/Lock Screen trigger is governed by the *private-community* framing tied to Content Visibility (§3) and BR-012, not by Community Discovery. Conflating the two would be a documentation error. VERIFIED as a distinction (two independently-stated settings with different described purposes).
11. **SEO/public visibility:** Plausible relationship (a publicly discoverable community is more likely to be indexable) but nothing in the app states or implies SEO behavior explicitly. UNKNOWN.
12. **Does this affect invitations?** Believed no — an invitation is a direct, targeted link/channel that should bypass general discoverability by design, but this was not tested by generating and following an invite link anonymously. INFERRED / NEEDS CONFIRMATION.
13. **Does this affect signup/join?** Not directly — this setting only governs whether a person *finds* the community; the join mechanism itself is the separate Join Process setting (§4). VERIFIED as a conceptual distinction.
14. **Does this affect other modules?** Explore (platform layer) directly; Community Profile indirectly. See dependency matrix, §16.

---

## 3. Setting: Content Visibility — "Who can view the content?"

| Attribute | Value |
|---|---|
| Setting Type | Single-select, 2 radio options |
| Options | Internet Users (Recommended) · Only Community Members |
| Default | "Internet Users" marked "(Recommended)" — actual system default on new-community creation NEEDS CONFIRMATION |
| Current live value (Wellness Warriors) | Internet Users — VERIFIED |
| Who can change it | Admin-level role |
| What it controls | Per the exact tooltip: *"Choose who can view the content shared within your community."* Singular, undifferentiated "content" — this phrasing is itself an important finding (see below). |
| Business rule | CM-SET-002 (§18) |
| Status | VERIFIED (mechanism, blanket framing) / NEEDS CONFIRMATION (per-module enforcement, see table) |

**Key finding — this reads as ONE blanket toggle, not a per-module setting.** The screen's own language ("the content shared within your community," singular) gives no indication that different Feature-registry modules can be exempted individually. Do not assume finer-grained visibility exists per module unless a specific module's own settings (once documented) state otherwise.

**Dependency map — module by module** (per the user's explicit list; none of these were individually re-tested as an anonymous visitor this session, so all carry NEEDS CONFIRMATION for the *specific module's actual enforcement*, even though the blanket-toggle mechanism itself is VERIFIED):

| Module | Governed by Content Visibility (as best evidence indicates)? | Status |
|---|---|---|
| Feed / Posts | Yes — presumed primary target of "content shared within your community" | INFERRED |
| Events | Yes, if treated as community content | INFERRED |
| Courses | Yes, if treated as community content | INFERRED |
| Career Opportunities | Yes | INFERRED |
| Fundraising Initiatives | Yes | INFERRED |
| Companies & Services | Yes | INFERRED |
| Newsletter | Unclear — Newsletter is delivered by email, not "viewed" on the community surface in the same sense; this setting may not apply to it at all | NEEDS CONFIRMATION |
| Groups/Spaces | Unclear whether a Space can independently override this (ties into the still-open per-Space override question, BR-010) | NEEDS CONFIRMATION |
| Offers | Uncertain — Offers gate content behind a Stripe paywall (a different mechanism than open/closed community visibility); an Offer might stay gated regardless of this setting | NEEDS CONFIRMATION |
| Media Center | Yes, if treated as community content | INFERRED |
| Community Profile | Likely always visible regardless (a "locked" preview is still shown, per Landing Page, §13) — this setting's role vs. the Lock Screen's role needs disambiguating | NEEDS CONFIRMATION |
| Search/Explore | Discovery (§2) and content visibility are separate — a community could be discoverable but its content still hidden until joining | INFERRED |
| Shared links | Related to, but distinct from, Email Collection (§5), which specifically targets shared-link visitors | INFERRED |
| Logged-out users | Directly targeted population when this = Only Community Members | VERIFIED (by description) |

**Do not assume uniform behavior across all rows above** — this table states the best current evidence, not a confirmed exhaustive test. Each row should be re-verified once that module gets its own documentation pass.

---

## 4. Setting: Join Process — "What is the process to join?"

| Attribute | Value |
|---|---|
| Setting Type | Single-select (2 primary options) + a conditional multi-select that only appears under one of them |
| Options | Open Joining (Recommended) · Approval Required |
| Conditional field | Under **Open Joining only**, a role multi-select appears (observed live value: "Moderator, Contributor"; earlier in this same session it showed "Viewer, Contributor" — the selected roles themselves are environment/test data, not a fixed default) with the caption *"Only selected roles will be shown to new users joining this community."* Selecting **Approval Required** removes this field entirely — VERIFIED by direct interaction (clicked between the two options and observed the field appear/disappear; change was not saved). |
| Current live value (Wellness Warriors) | Open Joining — VERIFIED |
| Who can change it | Admin-level role |
| Business rule | CM-SET-003, CM-SET-004 (§18) |
| Status | VERIFIED (mechanism) / **CONFLICT DETECTED below** |

**Conceptual workflow chain** (per the user's supplied example, annotated with what this session could and could not verify):

```
User discovers community                          (§2 Community Discovery)
  ↓
Community URL                                      (§14 Domain — VERIFIED exists, not independently tested end-to-end)
  ↓
Signup / Join
  ↓
Join Process Setting                                ← this section
  ↓
Open Joining  OR  Approval Required
  ↓
Application / Join Request                          (only if Approval Required — see CONFLICT below)
  ↓
Admin Decision
  ↓
User becomes Community Member
  ↓
Directory / Profile / Permissions / Features
```

### CONFLICT DETECTED

```
Documented Requirement: Join process configuration determines whether the Applications
  queue is used at all (community-management-rules.md, BR-011): "under Open Joining, no
  approval queue is used."

Observed Application Behavior: With Join Process = Open Joining (VERIFIED live value),
  the Applications / Join Requests screen (in-app title: "Join Requests",
  /community-management/join-Requests) is NOT empty — it lists 14 pending requests, every
  one of them tagged with the same named Membership Plan, "Growth Plan for Networked
  Community and It's Strength". That exact plan was independently confirmed to exist on
  the Membership Plans screen (Free, scoped to "Feed", Published).

Difference: The general "What is the process to join?" setting is not the only thing that
  populates the Join Requests queue. Requesting to join via a specific Membership Plan
  appears to route through Join Requests for admin approval regardless of the community's
  general Open Joining / Approval Required setting.

Possible Impact: The settings-dependency-map.md and module-dependency-map.md language
  describing "Applications queue populated only under Approval Required" is incomplete —
  it describes the general/no-plan join path only. Any future test-case design for Join
  Process must treat "join with a plan" and "join without a plan" as two separate paths
  with two different approval mechanisms, not one.

Question for Confirmation: Is it correct that *any* Membership Plan (not just paid ones —
  this plan is Free) always requires admin approval via Join Requests, independent of the
  general Join Process setting? Or is this specific plan separately configured to require
  approval, with other plans potentially following the general setting instead?
```

This is logged here and cross-referenced from `module-dependency-map.md` and `community-management-rules.md` (BR-011's status note) rather than silently editing the earlier documented assumption away, per `CLAUDE.md` §Source of Truth Rules.

**Modules affected by Join Process** (per the user's specific list):

- **Applications / Join Requests** — central; see CONFLICT above. VERIFIED to exist and be populated; NEEDS CONFIRMATION on the exact trigger logic.
- **Invitations** — believed to bypass the general Join Process entirely (an invitation is a direct, pre-authorized channel), but not independently tested this pass. INFERRED / NEEDS CONFIRMATION.
- **Manage Users / Current Users** — a successful join (either path) results in the user appearing here (BR-009, BR-027, both already VERIFIED/CONFIRMED in the prior pass).
- **Directory** — downstream of Current Users, already VERIFIED (BR-027).
- **Roles** — the Open-Joining-only role-scope multi-select (new finding, VERIFIED above) directly ties Join Process to which roles a new user can even select at signup.
- **Permissions** — once a role is assigned via the join flow, that role's Privileges apply immediately; conceptual, not independently re-tested this pass. INFERRED.
- **Notifications** — whether a new join request or new member triggers an admin-facing notification was not checked this session. NEEDS CONFIRMATION.
- **Identity Verification** — the Identity Verification screen's own copy states verification can be required *"before or after they join"* (VERIFIED, exact wording, §11) — meaning it can sit at more than one point in this chain depending on configuration. Exact ordering relative to Join Process/Applications NEEDS CONFIRMATION.
- **Membership Plans** — directly implicated by the CONFLICT above; VERIFIED to be a live trigger for the Applications queue.
- **Paid Communities** — the specific plan observed happens to be Free, so this pass could not confirm whether a *paid* plan behaves identically or additionally requires a completed Stripe payment before appearing in Join Requests, or after admin approval. NEEDS CONFIRMATION.

---

## 5. Setting: Collect Emails from Unverified/Logged-out Users?

| Attribute | Value |
|---|---|
| Setting Type | Single-select, 3 radio options |
| Options | Force Collect · Add Subscribe Button · Off |
| Default / current live value (Wellness Warriors) | Off — VERIFIED |
| Who can change it | Admin-level role |
| Trigger (exact tooltip, VERIFIED) | *"Enable this option if you want to collect email addresses from users who access community content via a shared link without logging in. This ensures better tracking, engagement, and security."* |
| Business rule | CM-SET-005 (§18) |
| Status | VERIFIED (mechanism, exact copy) / INFERRED or UNKNOWN (storage/downstream linkage) |

**Per-option behavior (all three descriptions VERIFIED, exact copy):**
- **Force Collect** — *"Ask for email before showing content"* — a hard gate; content is withheld until an email is provided.
- **Add Subscribe Button** — *"There would be a subscribe button that users can optionally click on"* — content is shown regardless; the button is opt-in.
- **Off** (current value) — *"Allow guests to view content without email capture"* — no collection at all.

**Answers to the specific questions:**
- **Where is it displayed?** Presumed to appear on the specific shared-content view reached via a shared link (per the trigger description) — exact UI placement (modal vs. inline banner vs. gated page) was **not** independently reproduced this session (would require generating a shared link and opening it as a logged-out visitor). NEEDS CONFIRMATION.
- **Who sees it?** Specifically people arriving via a *shared link* without being logged in — not general anonymous browsing of the community at large. VERIFIED by the trigger's own wording ("via a shared link").
- **Where is the collected email stored?** Believed to feed the Subscriber list (`Community Management → Subscriber`, already documented as supporting a "Non Member" status per BR-021), but this was not independently confirmed this pass by performing the flow and checking for a new Subscriber row. INFERRED.
- **Does it connect to Newsletter?** If it does feed Subscriber, then yes by extension (BR-021 already ties Subscriber to Newsletter targeting) — INFERRED, one level removed from directly confirmed.
- **Does it connect to Community Invitations?** No evidence either way. UNKNOWN.
- **Does it connect to Notifications?** No evidence either way. UNKNOWN.
- **Does it affect logged-in users?** No — explicitly scoped to "Unverified/logged out Users" by the setting's own name. VERIFIED.
- **Does it affect community members?** No — members are, by definition, already logged in/verified, so this setting has no bearing on them. VERIFIED (by logical exclusion from the setting's own scope).

---

## 6. Setting: Community Vertical Menu Visibility — "Who can view the community vertical menu?"

| Attribute | Value |
|---|---|
| Setting Type | Single-select, 2 radio options |
| Options | Internet Users (Recommended) · Only Community Members |
| Current live value (Wellness Warriors) | **Only Community Members** — VERIFIED (notably the one setting on this screen NOT left at its "(Recommended)" default in this test community) |
| Who can change it | Admin-level role |
| Exact tooltip (VERIFIED) | *"This is your community's left vertical menu, which helps display the value within your community. It's also how members navigate the different areas of your community once they join."* |
| Business rule | CM-SET-006 (§18) |
| Status | VERIFIED (mechanism, exact copy) / INFERRED (interactions with Features/Permissions) |

**Analysis:**
- **What menu is being controlled?** The left-hand vertical navigation panel inside a community (visible in the main app shell — e.g., the "Engineering / Web Team," "Nutrition & Diet," etc. groupings and Space links seen throughout this session's screenshots). VERIFIED by direct observation of that panel's location and content.
- **Which users see it?** Governed by this toggle: Internet Users (anyone) vs. Only Community Members. VERIFIED by description.
- **Which modules appear in it?** Spaces and Space-grouped navigation items, per this session's own screenshots (Engineering, Nutrition & Diet, Support & Motivation, etc., each containing one or more Spaces). INFERRED as the general pattern; the exact rule for which top-level modules (vs. only Spaces) populate this menu was not exhaustively tested.
- **What happens when a module is disabled** (via Features, §7)? Presumed removed from this menu the same way it's removed from top nav / Feed composer per BR-001 — INFERRED, not independently re-tested by disabling a feature and checking this specific menu.
- **Interaction with Feature Enable/Disable?** Yes, conceptually — a disabled Feature should not appear regardless of this visibility setting, since Feature enablement is a precondition, and visibility is about *who* sees an otherwise-enabled menu. INFERRED.
- **Interaction with Roles & Permissions?** Likely — a role without a given Privilege might still see a menu item but be blocked from acting inside it, or might not see the item at all; this exact interaction was not tested this pass and belongs properly to the Permissions/Roles documentation turn. NEEDS CONFIRMATION.
- **Interaction with Community Visibility (§2)?** These are independent settings with independently-set state in this test community (Discovery = Internet Users, Vertical Menu = Only Community Members) — proof they are NOT the same toggle and can diverge. VERIFIED.
- **Interaction with Content Visibility (§3)?** Same reasoning — independent, and observed to hold different values in this community (Content Visibility = Internet Users, Vertical Menu = Only Community Members). VERIFIED they are independently configurable; the practical effect of that divergence (a logged-out visitor could see content but not the navigational menu framing it) was not tested end-to-end. NEEDS CONFIRMATION.

---

## 7. Settings vs. Feature vs. Permission — the critical distinction

This distinction was explicitly requested as foundational for all future documentation. Using live examples pulled from this session (not the hypothetical ones in the prompt):

| Layer | Question it answers | Live example (VERIFIED) | Where it lives |
|---|---|---|---|
| **Community Setting** | Is this behavior turned on/off or configured *community-wide*, independent of any specific feature module? | *"Who can view the content?"* — a blanket visibility rule that is not itself a feature | `Community Management → Settings` |
| **Feature Setting** | Does this *module* exist in the community at all? | *"Wellness Feed"* — one line item in the Feature registry, own toggle, own description ("Feed: Share updates, see what others are saying, join the conversation.") | `Community Management → Features` |
| **Permission** | Can *this specific role* perform *this specific action* inside an already-enabled feature? | The Roles & Permissions Privileges matrix item controlling, e.g., who can create a post in Feed (documented separately in `roles-permissions-map.md`) | `Roles & Permissions → Set Permissions` |

**The distinction in practice, using this session's actual Feature registry text** (VERIFIED, from `Community Management → Features`): every Feature-registry item — Wellness Feed, Fitness Courses, Directory, Health Newsletter, Events, Media Center, Spaces, Analytics, Polls and Surveys, Job Opportunity, Company Directory and Services, Member Following, Website Builder, Offers, Fundraising Initiatives, Ask and Offer Help, Huddle, Webinar, Monetization, and several "Community/Moderation/Invitation Features" (Community Welcome Message, Community Guidelines and Expectations, Community Questions and Interests, Community Feedback Center, Report Content, Automated Content Moderation, Content Approval, Invitations, Applications, Referrals, Bulk Invite, Branded Emails) — is a *feature-existence* switch. None of these is a Community Setting, and none is a Permission. A Setting sits **above** all of them (it can apply regardless of which features are enabled); a Permission sits **below** each one (it only matters once that specific feature is already on).

**Ordering for future analysis:** Setting (is this behavior allowed at all, community-wide?) → Feature (does the relevant module exist in this community?) → Permission (can this role use it?) → the individual user's actual access. This ordering is now formalized in §9 below and should be applied to every future module.

---

## 8. Settings → Roles & Permissions — decision model

**Conceptual model (per the user's request), annotated with what this session could verify:**

```
Can User Create Post?
  ↓
Community Feature Enabled? (Features → "Wellness Feed" = On)         — VERIFIED (Feed is on in this community; feature registry list captured live)
  ↓ YES
User Role Has Feed Access? (Roles & Permissions → Set Permissions)   — NOT independently re-tested this pass; belongs to the Permissions module's own turn
  ↓ YES
User Has Create Post Permission? (Privileges matrix)                 — same as above, NEEDS CONFIRMATION this pass
  ↓ YES
Two-Step Approval Required? (Community Management → Permissions)     — already documented (BR-003, OBSERVED in the prior pass)
  ↓ YES / NO
Create Post Workflow
```

**This is a conceptual chain, not a fully re-verified business rule as of this pass.** The only new link this session adds with direct evidence is the *first* gate (Feature enablement — VERIFIED, since the live Feature registry was read in full, §7) and confirmation that Settings (Content Visibility, Join Process) sit logically *before* this chain even starts (a user must be able to view/join before role-based posting permissions become relevant at all). The Role → Permission → Feature-action steps themselves are carried forward from the existing `roles-permissions-map.md` (already OBSERVED in the prior architecture pass) and were not re-tested live in this Settings-focused session. Do not treat this diagram as a newly-confirmed business rule end-to-end — it is a structural model for how to *think about* the chain, to be filled in with live-tested specifics when Permissions is documented next.

---

## 9. Settings → Notifications

**Setting → Trigger → Notification → Recipient → Delivery Channel**, using this session's live findings from `Community Management → Notifications`:

| Setting | Trigger | Notification scope | Recipient options (VERIFIED, newly discovered) | Delivery Channel |
|---|---|---|---|---|
| Mute All Notifications | Admin toggle | Suppresses all community-level notification output | N/A | N/A |
| Who receives notifications? | N/A (a recipient-scope setting, not itself a trigger) | Governs recipient scope for every trigger below | **All Community Members** (current value) · **By User Role** ("Users based on their role receive notifications") · **Only Super Admin** ("Only the Super Admin receives notifications") — VERIFIED, all three options read directly from the live dropdown | N/A |
| Per-content-type toggles | General Posts, Events, Career Opportunities, Companies and Services, Fundraising Initiatives, Polls and Survey, Ask and Offer Help — each independently toggleable | One notification per triggering action in that content type | Governed by "Who receives notifications?" above | In App and/or Email, independently checked per type — VERIFIED |
| Email Digest | Batches the Email channel above instead of sending immediately | Same content types as above, digested | Same as above | Email only. Full frequency option set (VERIFIED, read directly from the live dropdown): **Daily, Every other day, Twice a week, Once a week (current value), Twice a month, Once a month** |
| Chat | N/A — explicitly excluded | Per-user only | Individual user preference, not admin-configurable | Chat module only |

**This resolves a previously-open item.** `settings-dependency-map.md` §7 had marked *"whether narrower scopes are selectable"* for "Who receives notifications?" as TO BE CONFIRMED. It is now VERIFIED: yes, two narrower scopes exist (By User Role, Only Super Admin) in addition to All Community Members. See §16 and the updated architecture file.

**Settings that influence notifications, specifically (not just the Notifications screen itself):** Join Process (§4) — a join request/decision may plausibly trigger an admin-facing notification, NEEDS CONFIRMATION, not tested this pass; Identity Verification (§11) — completion/failure of verification may trigger a notification, NEEDS CONFIRMATION.

---

## 10. Settings → Identity Verification

**Trigger → User → Condition → Workflow → Affected Modules**, from the live `Community Management → Identity Verification` screen (VERIFIED, exact copy captured 2026-08-25):

- **Header framing (VERIFIED, exact):** *"Add an extra layer of trust and safety to your community. Identity Verification lets you verify members' age, location, and background before or after they join — ensuring your community stays secure, authentic, and aligned with your membership requirements."*
- **Feature Control (VERIFIED, exact):** *"Turn Identity Verification on to require members to complete verification before gaining access to your community or immediately after joining. When off, all verification requirements are disabled."* A single master toggle ("Identity Verification — Enables all settings below") gates everything else on the page; observed OFF in this test community, with every other control on the page correspondingly disabled/greyed out.
- **Trigger:** the master toggle being ON; the exact point in the join flow (before vs. after) is admin-configurable per the header text but the specific mechanism selecting "before" vs. "after" was not located/tested this pass. NEEDS CONFIRMATION.
- **User:** any user attempting to join a community with this feature enabled.
- **Condition — fee structure (VERIFIED, exact, including a concrete worked example the app itself provides):** a flat **$1.50 per-user verification fee**, payer choice of "Charge Me" (community pays, current selection) vs. "Charge the Users" (member pays during signup). The screen's own "Checkout Summary" example directly ties this to platform Billing: *Community Bill: $170 (Professional Plan) → Total verification done in month: 12 users (example) → Per Verification Cost: $1.50 → Total Community Bill: $188* (170 + 12×1.50 = 188, confirmed arithmetically consistent). This is a **new, concrete, CONFIRMED cross-module dependency**: Identity Verification fees post directly onto the platform Billing invoice, stacked on top of the plan price. It also explicitly states a plan name/price example ("$170 Professional Plan"), consistent with — and now more concretely evidencing — the platform Billing tier list already on file.
- **Condition — a specific and important billing rule (VERIFIED, exact quoted note):** *"Note even if after verification, the user doesn't qualify due to your restriction, the cost would still be added on your bills."* — a **failed** verification still incurs the fee. This is a new business rule (CM-SET-007, §18).
- **Verification checks available (VERIFIED, exact):** Age Restrictions ("Require members to be at least [__] years old," with a Configure link) and Country Restriction ("Allow members only from these countries: [Select Countries]," with a Configure link). Neither's Configure modal was opened this pass — the exact age-entry / country-list UI is **NEEDS CONFIRMATION**.
- **Verification provider (partially resolves a prior open item):** the exact provider name is still not stated, but the app now explicitly confirms (VERIFIED, exact quote): *"Verification data is securely processed by our verification provider. Networked never stores or retains sensitive identity information."* This confirms a third-party provider is used and that Networked itself is not the data custodian — narrower than fully UNKNOWN, but the provider's identity remains **NEEDS CONFIRMATION**.
- **Workflow:** Join Process (§4) → (if Identity Verification is On) verification gate, before or after the join decision depending on configuration → Billing charge posted per verified (or attempted) user.
- **Affected modules:** Community join flow / Applications (§4), Billing (platform layer, concretely evidenced above), Membership Plans (the header explicitly frames this feature around "membership requirements," tying it to monetization, §12).
- **Unknowns:** exact before/after join ordering mechanism; the verification provider's identity; the exact Age/Country Configure UI.

---

## 11. Settings → Paid Community / Monetization

**Dependency chain (per the user's example), annotated with this pass's live findings:**

```
Paid Community
  ↓
Stripe Connection                    (Connect Stripe — screen exists, not re-opened this pass; carried forward as OBSERVED from prior architecture pass)
  ↓
Membership Plan                      VERIFIED live: "Growth Plan for Networked Community and It's Strength" (Free, scoped to "Feed", Published) and
                                      "No Cost" (Free, unscoped ("-"), Published) both exist on this community's Membership Plans screen
  ↓
Invitation / Join                    VERIFIED: this specific plan drives entries into the Join Requests queue (§4 CONFLICT DETECTED) — i.e., a
                                      Membership Plan join attempt routes to admin approval regardless of the general Join Process setting
  ↓
Payment                              NOT independently tested this pass (both live plans on this community happen to be Free — a genuinely paid
                                      plan's Stripe checkout flow was not exercised)
  ↓
Membership
  ↓
Feature Access                       Plans are scope-limited (e.g., to "Feed") per BR-022 (already OBSERVED in the prior pass)
```

**New, concrete finding this pass:** Identity Verification's fee mechanism (§11 above) is a *second*, independent monetization thread that stacks onto the platform Billing invoice — separate from the community's own Stripe/Membership-Plan revenue collection. Do not conflate "the community charges its members via Membership Plans" with "the community may itself be charged extra by the platform for running Identity Verification" — both exist, and Identity Verification's cost model was newly and concretely evidenced this pass, whereas the Stripe/Membership-Plan payment step itself remains **NEEDS CONFIRMATION** (untested with an actual paid plan).

---

## 12. Settings → Landing Page

**Community Settings → Community Visibility → Landing Page → Logged-out User → Member → Non-member**

The Landing Page screen (`Community Management → Landing Page`) is explicitly labeled internally as a **"Lock Screen"** (VERIFIED, exact in-app section heading), with Design tabs for Header / Body / Footer content and a "Remove Lock Screen" toggle. Live preview captured this pass (VERIFIED, exact copy from this community's configured Lock Screen):

> **Header:** "Join the Wellness Warriors — Your supportive community for wellness and fitness." [Join Community button]
> **Body:** "Welcome to Wellness Warriors! 🌿 This is your dedicated space for enhancing health and achieving fitness goals... Discover personalized diet plans, engage in fitness conversations, and enjoy a wealth of resources targeted at promoting holistic wellness."
> **Footer:** "Join the Movement — Become a part of Wellness Warriors and start or continue your wellness journey today." [Join Community button]

**How Settings drive this (carried forward from BR-012, already OBSERVED, and consistent with this pass's findings):** a Private/restricted community (Content Visibility = Only Community Members) routes non-members to this Lock Screen regardless of the configured default non-member landing page (`Customizations`). Community Discovery (§2) is a *separate* gate — a community could be discoverable (appears in Explore) yet still show this Lock Screen to anyone who isn't a member, because visibility of *content* (§3), not discoverability, is what triggers the lock. This distinction (already flagged in §2, Q10) is repeated here because it is easy to conflate the two settings when reasoning about the Landing Page specifically.

**Not independently re-tested this pass:** the exact behavior for a logged-in non-member vs. a fully logged-out visitor arriving at the Lock Screen — whether they see identical content or a variant (e.g., a logged-in non-member might see a different Join Community CTA state). NEEDS CONFIRMATION.

---

## 13. Settings → Website / Custom Domain

**Settings → Custom Domain → Website Builder → Social Login → Community URL**

The `Community Management → Domain` screen (VERIFIED, live text) offers: **Community URL (Link)** — a Prefix URL field with a Copy Link action (this is the Networked default-domain behavior) — and **Add Custom Domain**, a separate flow gated behind a "Continue" step not completed this pass.

**Separating default-domain from custom-domain behavior (carried forward from BR-013/BR-014, already OBSERVED/CONFIRMED in the prior pass, not contradicted by anything found this session):**
- **Default Networked domain:** Website Builder is blocked ("Domain not connected" state, BR-013); social login options are shown by default on the logged-out state (BR-014, CONFIRMED business-stated, still NEEDS CONFIRMATION as independently reproduced).
- **Custom domain:** connecting one is a prerequisite that unlocks the Website Builder (BR-013) and unlocks per-domain social login configuration (BR-014).

**Do not assume additional identity/social providers beyond what is already on file** (Google/Apple/LinkedIn/X, per prior business input) — nothing new on this topic was observed this pass.

---

## 14. Settings Change Impact Analysis

Reusable format, applied to the five Settings-screen controls (to be reused for every future module's settings, per the user's instruction):

| Setting | If Option A | If Option B | Affected Modules | Affected Users | UI Impact | Workflow Impact | Notification Impact |
|---|---|---|---|---|---|---|---|
| Community Discovery | **Internet Users:** community appears in platform Explore/search | **Only Community Members:** hidden from Explore/search | Explore, Community Profile (INFERRED) | Anonymous + logged-in non-members | Community card present/absent in Explore | First gate in the Join Process chain | None observed |
| Content Visibility | **Internet Users:** shared content viewable without membership | **Only Community Members:** content hidden behind membership | All Feature-registry content modules (blanket toggle, per-module enforcement NEEDS CONFIRMATION), Landing Page (via BR-012) | Anonymous + logged-in non-members | Content rendered vs. Lock Screen shown | Gate before any content-consumption workflow | None observed |
| Join Process | **Open Joining:** immediate membership, optional role-scope restriction on who's offered at signup | **Approval Required:** routes to Join Requests queue | Applications/Join Requests, Manage Users, Directory, Roles (role-scope field), Membership Plans (independently — see CONFLICT, §4) | Prospective members | Role-scope multi-select appears only under Open Joining | Determines whether an Admin Decision step exists in the join chain | Plausible admin-facing notification on new request/join — NEEDS CONFIRMATION |
| Email Collection (unverified/logged-out) | **Force Collect:** hard gate before content shown; **Add Subscribe Button:** optional, content still shown | **Off:** no collection | Subscriber (INFERRED), Newsletter (INFERRED, one level removed) | Anonymous shared-link visitors only | Gate or optional button on shared-link view (exact placement NEEDS CONFIRMATION) | Precedes any Subscriber-record creation | None observed |
| Vertical Menu Visibility | **Internet Users:** left nav visible to anyone | **Only Community Members:** left nav hidden from non-members | Spaces/left-nav rendering; interacts with Feature enablement (INFERRED) and Roles & Permissions (NEEDS CONFIRMATION) | Anonymous + logged-in non-members | Left panel present/absent | Affects how a non-member perceives community structure before joining | None observed |

---

## 15. Settings Dependency Matrix

| Setting | Controls | Depends On | Affects | Related Permissions | Related Roles | Related Modules | Related Notifications |
|---|---|---|---|---|---|---|---|
| Community Discovery | Platform-level discoverability | Nothing upstream (top-level gate) | Explore, Community Profile | None directly | None directly | Explore | None |
| Content Visibility | Blanket content-viewing gate | Nothing upstream | All content modules (per-module enforcement NEEDS CONFIRMATION), Landing Page | None directly | None directly | Feed and all Feature-registry content modules, Landing Page | None |
| Join Process | Whether joining is immediate or approval-gated; which roles are offered at signup (Open Joining only) | Community Discovery (must be found first, conceptually) | Applications/Join Requests, Manage Users, Directory, Roles | Role assignment cascades to Privileges (conceptual, §9) | Viewer/Contributor/Moderator/etc. — whichever roles the admin selects in the Open-Joining role-scope field | Membership Plans (independent trigger, see CONFLICT §4), Identity Verification (ordering NEEDS CONFIRMATION) | Plausible admin notification, NEEDS CONFIRMATION |
| Email Collection | Anonymous shared-link email capture | Content Visibility (a shared link only matters if content can be gated at all) | Subscriber (INFERRED), Newsletter (INFERRED) | None directly | None directly | Subscriber, Newsletter | None observed |
| Vertical Menu Visibility | Left-nav visibility | Nothing upstream | Spaces/left-nav rendering | Interacts with Feature enablement and Roles & Permissions (NEEDS CONFIRMATION) | None directly confirmed | Spaces | None |

---

## 16. Settings Knowledge Graph

Full Mermaid diagrams and entity table live in [`../architecture/knowledge-graph.md`](../architecture/knowledge-graph.md) §11 ("Community Management → Settings — Deep Dive," added 2026-08-25) per the no-duplication rule — this section exists so a reader of this file knows where to find them rather than repeating the diagrams here.

---

## 17. Business Rules (CM-SET-xxx)

**A new, third rule-ID convention, used deliberately.** This deep-dive file follows the exact format the user requested for this analysis (`CM-SET-001`, `CM-SET-002`, …), which is distinct from both the existing flat `BR-001`–`BR-027` table (`business-rules/community-management-rules.md`) and the embedded `rule:<module>-xxx` convention used in the Login/Sign Up/Social Login/Feed docs. Going forward, **a per-module-area deep-dive file uses its own `CM-<AREA>-NNN` sequence**; the flat `BR-xxx` table remains for Community-Management-wide rules not tied to one specific deep-dive file. See `../../CLAUDE.md` §Business Rules and §Documentation Rules for the reconciliation note.

| Rule ID | Rule | Condition | Expected Behavior | Affected Modules | Source | Status |
|---|---|---|---|---|---|---|
| CM-SET-001 | Community Discovery controls whether the community is surfaced via platform-level search | Discovery = Internet Users vs. Only Community Members | Community card appears/disappears in Explore | Explore | Settings screen, live | VERIFIED (mechanism) |
| CM-SET-002 | Content Visibility is a single blanket toggle governing community content as a whole, not a per-module setting | Content Visibility = Internet Users vs. Only Community Members | All community content is either open or gated behind membership; no per-module exception is indicated by the app's own copy | All Feature-registry content modules | Settings screen, live | VERIFIED (mechanism) / NEEDS CONFIRMATION (per-module enforcement) |
| CM-SET-003 | Under Open Joining, an admin may restrict which roles are offered to a newly joining user via a role multi-select; this field does not exist under Approval Required | Join Process = Open Joining | Role multi-select field appears; new users are only offered the selected roles | Roles, Manage Users | Settings screen, live interaction | VERIFIED |
| CM-SET-004 | Membership-Plan-based join requests route to the Join Requests queue for admin approval independent of the general Join Process setting | A user attempts to join under a specific Membership Plan | Request appears in Join Requests regardless of whether Join Process = Open Joining or Approval Required | Applications/Join Requests, Membership Plans | Live observation — see CONFLICT DETECTED, §4 | VERIFIED (for the one Free plan observed) / NEEDS CONFIRMATION (generalization to paid plans) |
| CM-SET-005 | Email collection from unverified/logged-out users applies only to visitors arriving via a shared link, and only while logged out | Email Collection ≠ Off | Force Collect gates content; Add Subscribe Button offers an optional capture; Off captures nothing | Subscriber (inferred) | Settings screen, live | VERIFIED (mechanism) / INFERRED (Subscriber linkage) |
| CM-SET-006 | Vertical menu visibility is independently configurable from both Community Discovery and Content Visibility, and can hold a different value than either | Vertical Menu Visibility set separately | A community can be publicly discoverable and have publicly visible content while still hiding its left navigation menu from non-members (as observed live in Wellness Warriors Community) | Spaces/left-nav | Settings screen, live (all three settings observed with different values simultaneously) | VERIFIED |
| CM-SET-007 | A failed Identity Verification (user doesn't qualify under a configured restriction) still incurs the per-user verification fee on the community's bill | Identity Verification = On, a restriction check fails | Fee is still added to the community's bill | Billing (platform layer) | Identity Verification screen, exact live copy | VERIFIED |
| CM-SET-008 | Identity Verification fees post as a per-verification line item on top of the platform Billing plan price, whether the community or the user is charged | Identity Verification = On | Community's Billing invoice includes plan price + (fee × verifications performed) | Billing (platform layer) | Identity Verification screen's live "Checkout Summary" worked example | VERIFIED |

---

## 18. QA Impact — high-level categories only (no test cases yet)

Per the user's explicit instruction, this is a category matrix, not test cases.

| Setting | Positive | Negative | Role-based | Permission-based | Configuration-based | Cross-module | Visibility | Logged-in | Logged-out | Member | Non-member | Notification | Regression | Security/Access | UI Visibility | Workflow |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Community Discovery | ✓ | ✓ | – | – | ✓ | ✓ (Explore) | ✓ | ✓ | ✓ | – | ✓ | – | ✓ | ✓ | ✓ | ✓ |
| Content Visibility | ✓ | ✓ | – | ✓ (per-module NEEDS CONFIRMATION) | ✓ | ✓ (all content modules) | ✓ | ✓ | ✓ | ✓ | ✓ | – | ✓ | ✓ | ✓ | ✓ |
| Join Process | ✓ | ✓ | ✓ (role-scope field) | ✓ | ✓ | ✓ (Applications, Membership Plans, Identity Verification) | – | – | – | – | ✓ | ✓ (plausible) | ✓ | ✓ | ✓ | ✓ |
| Email Collection | ✓ | ✓ | – | – | ✓ | ✓ (Subscriber, Newsletter) | – | – | ✓ | – | ✓ | – | ✓ | ✓ | ✓ | ✓ |
| Vertical Menu Visibility | ✓ | ✓ | ✓ (interaction NEEDS CONFIRMATION) | ✓ (interaction NEEDS CONFIRMATION) | ✓ | ✓ (Spaces) | ✓ | ✓ | ✓ | – | ✓ | – | ✓ | ✓ | ✓ | ✓ |

A "–" marks a category judged not applicable to that setting based on this pass's findings, not an oversight.

---

## Needs Confirmation — consolidated list for this file

1. Whether "(Recommended)" reflects the actual system default on new-community creation, for all three settings where it appears.
2. Whether a non-Admin role with a specific Community Management → Permissions grant can also reach this Settings screen.
3. Exact per-Space override mechanism for any of these five settings (long-standing open item, still unlocated).
4. Content Visibility's actual per-module enforcement (Newsletter, Spaces, Offers especially — see §3 table).
5. Whether Community Discovery affects direct-URL access, invitations, or SEO (§2, Qs 7/11/12).
6. Exact UI placement of the Email Collection prompt on a shared-link view.
7. Whether Email Collection actually creates a Subscriber record (mechanism believed but not reproduced).
8. Generalization of the Join-Requests-independent-of-Join-Process finding (CM-SET-004) to a genuinely paid Membership Plan.
9. Whether a new join request/decision triggers any notification.
10. Exact ordering of Identity Verification relative to the join decision (before vs. after), and the identity of the verification provider.
11. Vertical Menu Visibility's interaction with Feature enablement and Roles & Permissions.
12. Logged-out vs. logged-in-non-member differences on the Lock Screen.

---

## Note on documentation order (§21 of the originating request)

Per the user's new standing instruction, every future module is now documented in this fixed order: **Module → Settings → Permissions → Roles → Users → Features → Business Rules → Notifications → Admin/Moderation → Cross-Module Dependencies → Knowledge Graph → QA Impact.** This rule has been added to `../../CLAUDE.md` §Documentation Rules as a permanent rule (not duplicated here beyond this pointer). Community Management → Permissions is the explicitly confirmed next step and is **not** started in this file.
