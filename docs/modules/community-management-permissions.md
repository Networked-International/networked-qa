# Module Deep Dive: Community Management → Permissions

**Parent:** [`../README.md`](../README.md) · **Referenced by:** [`../../CLAUDE.md`](../../CLAUDE.md), [`community-management.md`](community-management.md) §3/§22
**Related documents:** [`../architecture/roles-permissions-map.md`](../architecture/roles-permissions-map.md) (source of truth for every permission ID and name — **not duplicated here**) · [`../architecture/module-dependency-map.md`](../architecture/module-dependency-map.md) · [`../architecture/settings-dependency-map.md`](../architecture/settings-dependency-map.md) · [`../architecture/knowledge-graph.md`](../architecture/knowledge-graph.md) §12 · [`../architecture/notification-architecture.md`](../architecture/notification-architecture.md) · [`../business-rules/community-management-rules.md`](../business-rules/community-management-rules.md)

**Classification key:** CONFIRMED (explicitly provided by the business) · OBSERVED (seen directly in the QA application UI) · INFERRED (reasonable interpretation, not explicitly verified) · UNKNOWN (not yet investigated) · TO BE CONFIRMED (needs Product/Business sign-off). This file continues the Community Management track's existing five-tag scheme (bridged to the newer VERIFIED/USER_PROVIDED/INFERRED/UNKNOWN/NEEDS CONFIRMATION scheme in `../../CLAUDE.md`).

**Note on duplication:** Every permission's exact ID, name, and description lives in [`roles-permissions-map.md`](../architecture/roles-permissions-map.md) §2–§4. This file analyzes *behavior, relationships, and impact* — it references permissions by their stable ID (`ADMIN-PERM-NN`, `PERM-<GROUP>-NN`, `REST-NN`) rather than restating their full descriptions. If a description is needed, follow the ID back to the map.

---

## 1. Permissions Module Overview

**Purpose.** Permissions is the control layer that determines, for every user in a community, four things: (a) whether a feature or piece of content is visible to them at all, (b) whether they can act on it (create/edit/delete/interact/administer/approve/moderate), (c) whether a UI control for that action is shown, and (d) whether an approval step or notification follows from that action. It sits between the community's Feature registry (is the module even switched on) and the individual user (what can *this* person do right now). — CONFIRMED (business framing) / OBSERVED (structural role in the app)

**Who can access/configure it.** Only Admin-level roles can reach `Community Management → Permissions` and `Community Management → Roles and Permissions`, per BR-026. Within Roles & Permissions, `PERM-CM-05` (Change User Roles), `PERM-CM-06` (Change Privileges), and `PERM-CM-07` (Change Restrictions) are themselves permissions — meaning permission-configuration access is itself gated by a permission, not a hardcoded platform rule beyond the Admin default. — OBSERVED

**Two distinct permission surfaces exist in this application** (established in `roles-permissions-map.md` §1, restated here because it is the load-bearing fact for this entire file):

| Surface | Screen | ID prefix | Scope | Count observed |
|---|---|---|---|---|
| Community-Administration Permissions | `Community Management → Permissions` | `ADMIN-PERM-NN` | ~13 cross-cutting admin capabilities, each "By User Role" | 14 rows (13 capabilities + 1 navigation link) |
| Privileges Matrix | `Roles & Permissions → Set Permissions` (per role, via "Edit Privileges") | `PERM-<GROUP>-NN` | Full per-feature action list, assignable per role | 85 items across 32 groups |
| Restrictions Matrix | `Roles & Permissions → Set Restrictions` (per role) | `REST-NN` | Peer-to-peer visibility/interaction blocks between two roles | 6 items |

These three tables are not interchangeable, and none of them fully explains user access alone — see §2 (Permission Model) and §22 (Decision Logic) for how they combine.

**Relationships to other layers:**
- **Roles** — Permissions and Restrictions are granted *to* a Role, never directly to a user (`roles-permissions-map.md` §1). A user's access is entirely a function of which Role(s) they hold.
- **Settings** — Community Settings (discoverability, content visibility, join process) and the Permissions screen operate at different points in the access chain: Settings mostly governs *anonymous/non-member* access and discovery, while Permissions/Privileges governs *member* action rights once inside. They interact at specific points (e.g., Join Process → Roles multi-select, documented in `module-dependency-map.md`).
- **Feature Settings** — A Feature must be enabled before its Privileges group is even meaningful; a disabled Feature removes both the module and its Privileges group from the matrix entirely (BR-001). Permission evaluation is therefore always downstream of Feature state.
- **User Access** — the practical, moment-to-moment outcome: what a specific logged-in user can see/do right now, after Feature, Role, Permission, and Restriction have all been applied.
- **UI Visibility** — every permission has a UI consequence (§24 below): hidden, visible-but-disabled, or visible-but-access-denied.
- **Business Rules** — BR-001 through BR-003, BR-019, BR-024 through BR-026 all originate from this module; new rules from this pass use the `CM-PERM-NNN` sequence (§26).
- **Notifications** — some permissions gate whether an action *can* fire a notification-triggering event at all (§23); this file documents the relationship but does not begin the Notifications module deep-dive itself, per the standing instruction not to move to Notifications yet.
- **Admin/Moderation** — Content Approval (`PERM-APPROVAL-01/02`) and Report Content (`PERM-REPORT-01/02/03`) groups are themselves permission-gated moderation tooling, cross-referenced in §17.

---

## 2. The Permission Model — Conceptual Hierarchy

This is the general model, established here and intended to be reused for every future module documented in this knowledge base (per the standing per-module analysis order in `../../CLAUDE.md`):

```
Community Setting (global/community-wide config)
        │
        ▼
Feature (Enabled / Disabled) ── gates whether the feature's Role/Permission rows even exist
        │
        ▼
Role (assigned to a user; a user may hold more than one)
        │
        ▼
Permission / Privilege (granted to the Role, per feature, per sub-action)
        │
        ▼
Restriction (peer-to-peer; may still block an otherwise-permitted action against a specific target role)
        │
        ▼
User (the individual holding one or more Roles)
        │
        ▼
Feature Access (does this user reach the feature/screen at all)
        │
        ▼
Action (the specific button/operation the user attempts)
        │
        ▼
Result (Allowed / Denied / Allowed-with-approval-step)
```

**Distinguishing the five control types**, since the terms are used loosely in casual conversation but mean structurally different things in this application:

| Term | What it is | Where configured | Granularity | Example |
|---|---|---|---|---|
| **Global / Community Setting** | Community-wide default that mostly governs anonymous/non-member discovery and join behavior | `Community Management → Settings` | One value per community (Space override TO BE CONFIRMED) | "What is the process to join?" = Approval Required |
| **Feature Setting** | On/off switch for an entire module, plus rename | `Community Management → Features` | One value per community per feature | Feed = Enabled |
| **Role** | A named bucket of users (Owner/Admin/Moderator/Contributor/Viewer, or custom) | `Roles & Permissions` role list | One or more per user | User holds "Moderator" |
| **Permission / Privilege** | A specific capability granted to a Role for a specific feature/sub-action | `Set Permissions` (per role) | Per role, per `PERM-<GROUP>-NN` row | Moderator has `PERM-FEED-02` (Post) checked |
| **Restriction** | A block on a Role's ability to see/message/interact with members of *another specific* Role | `Set Restrictions` (per role) | Per role-pair, per `REST-NN` row | Alumni cannot message Students (`REST-03`) |

A sixth term, **User Access**, is not a configuration surface at all — it is the *computed result* of running a specific user through all five layers above (see §22).

This hierarchy and table are written generically so they can be reused verbatim for Directory, Events, Courses, Offers, and every other module documented after this one, per the `../../CLAUDE.md` Documentation Rules.

---

## 3. Permission Inventory

**Documentation-engineering decision:** rather than restate all 85 Privileges-matrix rows plus 14 Community-Administration rows plus 6 Restriction rows here across a 13+-column table (which would duplicate `roles-permissions-map.md` in violation of `../README.md` Rule 2 — "Never duplicate a matrix"), this section gives the summary shape of the inventory and the join key. The full per-row detail (Permission ID, Name, Module, Type, Action, Description, Related Role/Setting/Feature) lives at:

- **Community-Administration Permissions:** [`roles-permissions-map.md`](../architecture/roles-permissions-map.md) §2 — `ADMIN-PERM-01` through `ADMIN-PERM-14` (14 rows).
- **Privileges Matrix:** [`roles-permissions-map.md`](../architecture/roles-permissions-map.md) §3 — `PERM-<GROUP>-NN` (85 rows, 32 groups).
- **Restrictions Matrix:** [`roles-permissions-map.md`](../architecture/roles-permissions-map.md) §4 — `REST-01` through `REST-06` (6 rows).

**Total inventory: 105 distinct permission/restriction items.** Nothing has been removed, merged, or simplified from what was directly observed in the live application — every item the business and the live UI surfaced is present in the map at a stable ID.

**Columns not natively present in the app and therefore not fabricated here:** the live UI does not expose a machine-readable "Affected User," "Related Notification," or "Admin Impact" field per permission row the way a structured export would — those relationships are *derived* and documented per-group in §§6–20 below (where they were actually confirmed) rather than invented wholesale for all 105 rows. Any row without a confirmed relationship is left absent rather than guessed, consistent with "Do NOT assume behavior."

**Per-group summary** (counts from `roles-permissions-map.md` §3):

| Group | Items | Group | Items |
|---|---|---|---|
| Community Welcome Message | 2 | Media Center | 5 |
| Community Guidelines and Expectations | 2 | Analytics | 1 |
| Webinar | 2 | Career Opportunities | 3 |
| Community Questions and Interests | 2 | Company Directory and Services | 2 |
| Feed | 6 | Fundraising Initiatives | 2 |
| Directory | 3 | Invitations | 1 |
| Community Management | 10 | Referrals | 2 |
| Spaces | 3 | Applications | 1 |
| Ask and Offer Help | 10 | Bulk Invite | 1 |
| Events | 4 | Community URL (Log In and Sign Up) | 1 |
| Polls and Surveys | 2 | Report Content | 3 |
| In-App Messaging | 1 | Community Feedback Center | 2 |
| Profiles | 1 | Content Approval | 2 |
| Huddle | 2 | Courses | 2 |
| Newsletter | 2 | Member Following | 2 |
| Offers | 2 | Website Builder | 1 |

(32 groups, 85 items — matches §5 below.)

---

## 4. Permission Action Types

The application does not label permissions with an explicit "Type" field in the UI — this taxonomy is derived by inspecting the verb in each permission's name and description. Per the instruction not to force a category that doesn't fit, several observed permissions genuinely span two buckets (noted below) and one requested category (**Delete**) has **no direct match** in the observed inventory — flagged rather than invented.

| Action Type | Matching permissions (by ID) | Notes |
|---|---|---|
| **View** | `PERM-CWM-01`, `PERM-CGE-01`, `PERM-CQI-01`, `PERM-FEED-01`, `PERM-DIRECTOR-01`, `PERM-SPACES-02`, `PERM-AOH-01/03/05/07/09`, `PERM-EVENTS-01/04`, `PERM-POLLS-02` (also Interact), `PERM-MEDIA-02/04`, `PERM-ANALYTIC-01`, `PERM-CAREER-01`, `PERM-COMPANY-01`, `PERM-FUND-01`, `PERM-CURL-01`, `PERM-REPORT-01`, `PERM-COURSES-01`, `PERM-NEWSLETT-02`, `PERM-OFFERS-01`, `PERM-FOLLOW-01`, `ADMIN-PERM-03` (partial — view is implicit in like/comment) | Largest category |
| **Create** | `PERM-CWM-02` (also Edit), `PERM-CGE-02` (also Edit), `PERM-CQI-02` (also Edit), `PERM-FEED-02`, `PERM-SPACES-03`, `PERM-AOH-02/04/06/08/10`, `PERM-EVENTS-02`, `PERM-POLLS-01`, `PERM-CAREER-02`, `PERM-COMPANY-02`, `PERM-FUND-02`, `PERM-HUDDLE-01`, `PERM-WEBINAR-01`, `PERM-COURSES-02`, `PERM-NEWSLETT-01`, `PERM-OFFERS-02` (also Edit), `PERM-WEB-01`, `ADMIN-PERM-01`, `ADMIN-PERM-05` | |
| **Edit** | `PERM-CWM-02`, `PERM-CGE-02`, `PERM-CQI-02`, `PERM-PROFILES-01`, `PERM-MEDIA-01`, `PERM-OFFERS-02`, `PERM-CM-04/06/07/08/09/10`, `ADMIN-PERM-08` | Several groups conflate Create/Edit into one checkbox rather than two |
| **Delete** | *(none directly observed)* | No permission row is named "Delete X." `PERM-CM-01` (Remove People) and `PERM-CM-02` (Block People) are the closest analogues but act on users, not content — classified under Manage instead. **Flag: TO BE CONFIRMED whether content deletion is gated by a permission not surfaced in this matrix, or is Admin-implicit.** |
| **Interact** | `PERM-FEED-03/04/05`, `PERM-POLLS-02`, `PERM-MSG-01`, `PERM-MEDIA-05`, `PERM-FOLLOW-02`, `PERM-HUDDLE-02`, `PERM-WEBINAR-02`, `ADMIN-PERM-03` | Likes, comments, share, follow, join a live session |
| **Manage** | `PERM-CM-01/02/03`, `ADMIN-PERM-11`, `PERM-BULK-01` | User/role administration, not content |
| **Approve** | `PERM-REFERRAL-02` (partial), `PERM-APPLICAT-01` (partial), `PERM-APPROVAL-02`, `ADMIN-PERM-09` | |
| **Reject / Decline** | `PERM-REFERRAL-02`, `PERM-APPLICAT-01` | Same checkbox covers both approve and decline in-app — not split into separate permissions |
| **Moderate** | `PERM-REPORT-01/02/03`, `ADMIN-PERM-09` | |
| **Configure** | `PERM-CM-04/05/06/07/08/09/10`, `ADMIN-PERM-12`, `ADMIN-PERM-13` | Overlaps heavily with Community Management group (§9) |
| **Join / Register** | `PERM-SPACES-02` (request to join), `PERM-EVENTS-03` (RSVP), `PERM-APPLICAT-01` (the applicant side is a Setting/workflow, not a permission — see §16) | |

**Note (per the instruction not to force the model):** the app's own UI groups permissions by *feature area* (the 32 groups in §5), not by *action type*. The Action Type taxonomy above is an analytical overlay for QA design purposes (§25), not a native UI concept — do not present it to stakeholders as an in-app category.

---

## 5. Permission Groups — Full List

The Privileges matrix (`roles-permissions-map.md` §3) contains **32 groups**, in the exact order they appear in-app:

1. Community Welcome Message
2. Community Guidelines and Expectations
3. Webinar
4. Community Questions and Interests
5. Feed
6. Directory
7. Community Management
8. Spaces
9. Ask and Offer Help
10. Events
11. Polls and Surveys
12. In-App Messaging
13. Media Center
14. Analytics
15. Career Opportunities
16. Company Directory and Services
17. Fundraising Initiatives
18. Invitations
19. Referrals
20. Applications
21. Bulk Invite
22. Community URL (Log In and Sign Up)
23. Report Content
24. Community Feedback Center
25. Profiles
26. Content Approval
27. Huddle
28. Courses
29. Newsletter
30. Member Following
31. Offers
32. Website Builder

**NEEDS CONFIRMATION:** the task brief referenced 33 named groups; only 32 were directly observed in the live Privileges matrix screen this pass. Two possibilities, neither confirmed: (a) the Community-Administration Permissions screen (§2 of the map, `ADMIN-PERM-NN`) is being counted as an implicit 33rd "group" by the business, since it is also permission-like but lives on a separate screen; or (b) a 33rd Privileges group exists but was not rendered/reached in this session (e.g., behind further scrolling or a collapsed section not expanded). Flagged rather than inventing a 33rd group to force the count to match.

**UI terminology vs. business terminology:** in every group above, the live in-app terminology matched the business-provided terminology exactly, with one confirmed exception already logged in `roles-permissions-map.md` — Huddle and Webinar are kept as two separate groups by the app (Create Live/Join Live vs. Create Huddle/Join Huddle) even though they describe the same underlying capability pattern. No other naming divergence was found this pass. — OBSERVED

---

## 6. Feed Permission Deep Analysis

Feed carries 6 privileges (`PERM-FEED-01` through `06`: View, Post, Add "Likes", Add/View "Comments", Share, Filter), plus 2 Community-Administration entries that reach into Feed (`ADMIN-PERM-01` "Who can post content?", `ADMIN-PERM-02` "Enable Two Step Posting", `ADMIN-PERM-03` "Who can add likes and comments to posts?"). This means **Feed posting is actually gated twice** — once by the Community-Administration capability and once by the Privileges-matrix checkbox — and the relationship between the two has not been independently stress-tested (e.g., does clearing `PERM-FEED-02` for a role also require clearing that role from `ADMIN-PERM-01`, or does the app resolve a conflict between them?). **NEEDS CONFIRMATION.**

**Live ground truth captured this pass (Viewer role, screenshot-verified 2026-08-25):**

| Privilege | Viewer state |
|---|---|
| View (`PERM-FEED-01`) | ✓ Checked |
| Post (`PERM-FEED-02`) | ☐ Unchecked |
| Add "Likes" (`PERM-FEED-03`) | ✓ Checked |
| Add/View "Comments" (`PERM-FEED-04`) | ✓ Checked |
| Share (`PERM-FEED-05`) | ✓ Checked |
| Filter (`PERM-FEED-06`) | ☐ Unchecked |

The Feed group carries a **"Partial Permission"** badge for Viewer (§ below), consistent with 4 of 6 sub-items checked.

**What happens when enabled vs. disabled (per permission, based on the description text captured live plus direct observation):**

- **View off:** the role cannot see Feed content at all — TO BE CONFIRMED whether this hides the Feed nav item entirely (Hidden UI) or shows an empty/access-denied Feed page (see §24 for the three-way UI-impact distinction; not independently tested per-role this pass).
- **Post off (Viewer's live state):** the role can view Feed but has no visible "Create Post" composer action for that role — INFERRED from the checkbox state and the general UI pattern observed elsewhere (disabled/hidden composer), not screenshotted for Viewer specifically this pass. **TO BE CONFIRMED.**
- **Likes off:** no ability to like content — INFERRED, not independently toggled and tested this pass.
- **Comments off:** no ability to comment or, per the combined "Add/View Comments" wording, possibly no ability to *see* comments either — the single checkbox covers both add and view, so disabling it is ambiguous between "can't comment" and "can't see comments at all." **NEEDS CONFIRMATION** which sub-behavior actually occurs, since the two are meaningfully different from a QA standpoint.
- **Share off:** cannot share content to external Networked communities (per the map's description). Does not affect in-community visibility.
- **Filter off:** cannot use Feed's filter controls; does not affect the underlying content shown, only the filtering UI.

**Cascading effects and interactions:**

- **Feature Enable/Disable:** if Feed itself is disabled in `Community Management → Features`, all 6 Feed privileges and both relevant Community-Administration rows disappear from configuration entirely (BR-001) — this is a hard upstream gate above all Feed permission logic.
- **Content Visibility (Settings):** Content Visibility (a Community Setting, documented in `community-management-settings.md` §2) governs whether *non-members* can see Feed content at all, which is a separate, earlier gate than the Feed `View` privilege (which governs *members*, by role). A non-member is stopped by Content Visibility before Feed permissions are ever evaluated. — INFERRED from the two features' separate configuration surfaces; the exact precedence order (which check runs first) was not independently instrumented. **TO BE CONFIRMED.**
- **Two-Step Posting:** interacts with `PERM-FEED-02` (Post) via the Content Approval group — see §7 immediately below. This is the most consequential interaction in the Feed group and is documented in full there.
- **Notifications:** Feed is one of the trigger types with an In-App/Email toggle pair in `Community Management → Notifications` (per `module-dependency-map.md` row 47). Whether a role lacking `PERM-FEED-04` (Comments) still receives comment notifications was not tested this pass — see §23.
- **Moderation:** Feed posts are the subject of Report Content (`PERM-REPORT-01/02/03`, §17) and Content Approval (§7). A user without `PERM-FEED-01` (View) presumably cannot report what they cannot see, but this chain was not independently verified. **TO BE CONFIRMED.**

Per the explicit instruction for this section: no behavior above is asserted as confirmed unless it was directly observed (View/Post/Likes/Comments/Share/Filter checkbox states for Viewer) or is a direct restatement of live in-app description text; everything else is marked INFERRED, NEEDS CONFIRMATION, or TO BE CONFIRMED as shown.

---

## 7. Two-Step Posting / Content Approval Workflow

**The chain, as directly observed:** `ADMIN-PERM-02` ("Enable Two Step Posting," a community-wide toggle, currently **OFF** in the live test community) → when ON, a new post from a role lacking the bypass privilege → routes to `Community Management → Content Pending Approval` → an Admin (or any role holding `PERM-APPROVAL-02`) reviews it → Approve publishes it to Feed / Decline does not. — OBSERVED (toggle state, queue screen, BR-003/BR-005)

**The two Content Approval privileges** (group 26 in §5):

| ID | Name | What it does |
|---|---|---|
| `PERM-APPROVAL-01` | Should be allowed to post without approval | Bypasses the Two-Step Posting gate for this role even when the community-wide toggle is on |
| `PERM-APPROVAL-02` | Should be allowed to access approval tool | Grants access to the Content Pending Approval queue/screen |

**Live ground truth (Viewer role, screenshot-verified 2026-08-25):** "Should be allowed to post without approval" = **✓ Checked**; "Should be allowed to access approval tool" = **☐ Unchecked**.

**This produces the checkbox-independence finding already logged in `roles-permissions-map.md` §5:** Viewer holds the "post without approval" bypass privilege, yet Viewer's Feed `PERM-FEED-02` (Post) is itself unchecked — meaning the bypass privilege is currently functionally moot for Viewer (a role that cannot post at all has nothing to bypass approval for). The app does not visibly grey out or auto-sync `PERM-APPROVAL-01` based on `PERM-FEED-02`'s state. **NEEDS CONFIRMATION** whether this is intentional (the two are deliberately independent, e.g. to pre-configure a role for a future Post grant) or an oversight worth flagging to the product owner.

**Who can do what, mapped explicitly:**

| Actor | Condition | Can do |
|---|---|---|
| Any role with `PERM-FEED-02` (Post) **and** `PERM-APPROVAL-01` checked | Two-Step Posting = On | Post publishes immediately, no approval step |
| Any role with `PERM-FEED-02` (Post) checked, `PERM-APPROVAL-01` unchecked | Two-Step Posting = On | Post enters Pending Approval queue |
| Any role, regardless of Content Approval checkboxes | Two-Step Posting = Off | All posts (subject to `PERM-FEED-02`) publish immediately — the whole Content Approval group is moot | INFERRED from the toggle's observed off state and its description; not independently re-tested with the toggle turned on this pass. **TO BE CONFIRMED.** |
| Role with `PERM-APPROVAL-02` checked | — | Can access/action the Content Pending Approval queue (approve/decline) |
| Role without `PERM-APPROVAL-02` | — | Cannot access the queue screen at all — TO BE CONFIRMED whether this is Hidden UI or an access-denied screen (§24) |

**Notification implications:** per BR-025 (CONFIRMED business statement, TO BE CONFIRMED screenshot), admins are meant to see a red-dot/count badge on the Content Pending Approval nav item when items are queued. This pass could not verify the badge because the live test community's queue was empty (Two-Step Posting = Off, no pending items existed). Whether the *submitting* user receives any notification when their post is approved/declined was not tested — **TO BE CONFIRMED**, and this is exactly the kind of Permission→Notification question flagged generally in §23.

**Separating CONFIRMED from TO BE CONFIRMED for this workflow, explicitly:**
- CONFIRMED/OBSERVED: the toggle exists, its current state, the two Content Approval privileges exist and their current Viewer-role states, the Pending Approval queue screen exists and is gated by the toggle (BR-005), admins can also approve from the Feed page directly per business input (BR-024, itself still TO BE CONFIRMED as not independently reproduced).
- TO BE CONFIRMED: exact behavior when the toggle is flipped ON in this test community; whether `PERM-APPROVAL-01`/`02` are role-independent of `PERM-FEED-02`; submitter-side notification on approval/decline; the badge (BR-025).

---

## 8. Directory Permissions

Three privileges: `PERM-DIRECTOR-01` (View), `PERM-DIRECTOR-02` (Basic Search), `PERM-DIRECTOR-03` (Advanced Search). Viewer holds a **"Full Permission"** badge for Directory (all 3 checked) — screenshot-verified 2026-08-25, the only group besides In-App Messaging, Analytics, and Member Following where Viewer holds full rather than partial permission.

**Relationships:**
- **Directory Settings** (`community-management.md` §2/§23, `settings-dependency-map.md`) — Content Visibility and Community Discovery settings govern whether *non-members* can reach Directory at all; the three Directory privileges above govern what a *member* can do once there. Same two-tier pattern as Feed (§6).
- **Custom Profile Fields / Field Layout** (`community-management.md` §24–25) — fields defined in Custom Fields become filterable Advanced Search criteria (`module-dependency-map.md` row 41); `PERM-DIRECTOR-03` (Advanced Search) is the privilege that determines whether a role can use those filters at all, regardless of how many custom filters exist.
- **Custom Field Filters** — gated behind `PERM-DIRECTOR-03` specifically, not `PERM-DIRECTOR-02` (Basic Search does not expose custom filters) — INFERRED from the naming and the settings-dependency-map's description of Advanced Search as the filter-capable mode; not independently tested with a custom field configured. **TO BE CONFIRMED.**
- **User Profile** — Directory listings are fed by Current Users (`module-dependency-map.md` row 38) and rendered using the Directory Card layout from Field Layouts (`community-management.md` §25).
- **User Restrictions** — `REST-01` (Cannot View Profile of) can block a specific role-pair from viewing a profile even when both roles hold full Directory View privilege — Restriction is evaluated independently of and in addition to the Directory permission (see §18 for the general Restriction-precedence question, itself NEEDS CONFIRMATION).
- **Community Visibility** — a Private community routes non-members to the Lock Screen before Directory is ever reached (BR-012), another instance of the Settings-gates-before-Permission pattern.

---

## 9. Community Management Permissions (Admin Capabilities)

Two overlapping but distinct sets touch "Community Management" as a subject:

**(a) The `PERM-CM-NN` Privileges group (10 items, group 7 of 32):** Remove People, Block People, Manage User Roles, Change Features, Change User Roles, Change Privileges, Change Restrictions, Change Community Color, Change Community Email Notifications, Change Third Party Tools. These are role-configurable like any other Privileges-group item — in principle a non-Admin role *could* be granted `PERM-CM-06` (Change Privileges), though BR-026 states only Admin reaches these screens by default.

**(b) The `ADMIN-PERM-NN` Community-Administration set (§2 of the map):** a smaller, separate list of cross-cutting capabilities (who can post, who can manage users, who can adjust settings, etc.) surfaced on the dedicated `Community Management → Permissions` screen rather than inside the Privileges matrix.

**Mapping to Community Management submodules:**

| Permission | Submodule affected |
|---|---|
| `PERM-CM-01` Remove People | Current Users (`community-management.md` §18) |
| `PERM-CM-02` Block People | Current Users |
| `PERM-CM-03` Manage User Roles | Current Users (bulk "Change User Role" action) |
| `PERM-CM-04` Change Features | Features (`community-management.md` §5) |
| `PERM-CM-05` Change User Roles | Roles & Permissions role registry (`community-management.md` §22) |
| `PERM-CM-06` Change Privileges | This same Privileges matrix — a self-referential permission |
| `PERM-CM-07` Change Restrictions | Restrictions matrix |
| `PERM-CM-08` Change Community Color | General/branding settings |
| `PERM-CM-09` Change Community Email Notifications | Notifications (`community-management.md` §4) |
| `PERM-CM-10` Change Third Party Tools | App Store (`community-management.md` §26) |
| `ADMIN-PERM-11` Who can manage users? | Applications, Invitations, Referrals, Current Users (broader than `PERM-CM-01/02/03` individually) |
| `ADMIN-PERM-12` Who can adjust community settings? | Settings, Permissions, Notifications, Features, Landing Page |
| `ADMIN-PERM-13` Who can access user roles and advanced permissions? | Roles & Permissions itself |

**NEEDS CONFIRMATION:** whether `ADMIN-PERM-11`/`12`/`13` are a coarser summary view of the finer-grained `PERM-CM-NN` items, or a genuinely independent gate evaluated in addition to them (i.e., does a role need both the relevant `ADMIN-PERM` and the relevant `PERM-CM` checked, or does one supersede the other?). Not independently tested this pass — same open question as the Feed double-gate in §6.

---

## 10. Content Interaction Permissions

"Content Interaction" is not itself a named group in the app; it is an analytical grouping across several groups' interaction-type sub-permissions, per the task brief's own framing:

| Interaction | Permission ID | Module mapped |
|---|---|---|
| Like | `PERM-FEED-03` | Feed |
| Comment | `PERM-FEED-04` | Feed, Notifications (comment trigger) |
| Share | `PERM-FEED-05` | Feed |
| Save | `PERM-MEDIA-01`/`PERM-MEDIA-03` (Add/Edit, Pin to Community Collection) | Media Center |
| Follow | `PERM-FOLLOW-02` | Member Following, User Profile |
| Report | `PERM-REPORT-02` | Moderation |
| Hide | `PERM-REPORT-03` | Moderation, Feed (hides posts by a specific user) |

All seven map to Feed/Media Center/Notifications/Moderation/User Profile/Roles as the brief anticipated. No permission for "Save" exists as a standalone Feed action distinct from the Media Center Add/Edit privilege — INFERRED that "saving" a Feed item is implemented via Media Center rather than a Feed-native bookmark feature; not independently tested. **TO BE CONFIRMED.**

---

## 11. Event Permissions

Four privileges (`PERM-EVENTS-01` View, `02` Post, `03` Register/RSVP, `04` View Going/Interested/Invited Lists). Dependencies:
- **Roles** — role-configurable like all Privileges-matrix items; no live per-role capture was done for Events this pass (Feed and Content Approval were the only groups screenshot-verified per-role — see §6/§7). **TO BE CONFIRMED** for any specific role beyond the general description text.
- **Feature Settings** — gated by the Events Feature toggle in `Community Management → Features`; disabling Events removes all 4 privileges from the matrix (BR-001 pattern).
- **Notifications** — Events is one of the trigger types with its own In-App/Email pair (`module-dependency-map.md` row 47); whether `PERM-EVENTS-03` (Register) is required to *receive* event notifications, or only to act on them, is untested. **TO BE CONFIRMED.**
- **User access / Event workflows** — `PERM-EVENTS-04` (View attendee lists) is a visibility-only permission distinct from Registration itself, meaning a role could in principle register (`03`) without being able to see who else is going (`04`), or vice versa — not tested together. **TO BE CONFIRMED.**

---

## 12. Group/Space Permissions

Three privileges (`PERM-SPACES-01` Pin to Menu, `02` View, `03` Create), plus one Community-Administration entry (`ADMIN-PERM-05` "Who can create Spaces?" and `ADMIN-PERM-10` "Who can pin Spaces to the menu?") — meaning Spaces, like Feed, is double-gated between the Community-Administration screen and the Privileges matrix (same open question as §6/§9).

- **Feed** — Spaces are described in the app as sub-communities with their own content; the exact Feed/Space content-sharing relationship (does a Space have its own independent Feed permission set, or inherit the community-wide one) is the subject of BR-010's still-open Space-override question. **TO BE CONFIRMED.**
- **Roles/User access** — `PERM-SPACES-02` (View) explicitly includes "and request to join" per its map description, meaning View and a join-request action are bundled into one checkbox rather than split, unlike Events (View vs. Register are separate).
- **Notifications** — not confirmed whether Space creation or join-request approval fires any notification trigger; Spaces does not appear in the `module-dependency-map.md` row 47 trigger list captured so far. **UNKNOWN.**

---

## 13. Messaging Permissions vs. the "Send Messages" Restriction

This is the most direct test case in the entire inventory for the Permission-vs-Restriction precedence question, and per the task brief's explicit instruction, **no precedence is assumed here.**

- **Permission:** `PERM-MSG-01`, "Send/Receive Messages" — a single combined checkbox (not split into separate Send and Receive permissions, unlike the brief's framing which anticipated two). This is itself a finding: the app does not offer independent control over sending vs. receiving in-app messages at the Privileges-matrix level. — OBSERVED (as named in the map)
- **Restriction:** `REST-03`, "Cannot Send Messages to [Role B]" — a peer-to-peer block, configured per role-pair, independent of the general `PERM-MSG-01` grant.

**The precedence question:** if Role A holds `PERM-MSG-01` (can send/receive messages generally) but also has `REST-03` configured against Role B, does the Restriction override the Permission for that specific target (expected, based on the general framing that Restrictions exist specifically to carve out exceptions to otherwise-granted permissions), or could a Restriction ever be overridden by a higher-level grant? **This was not tested live this pass — no two roles with a live Restriction configured between them were exercised.** Marking this explicitly as **TO BE CONFIRMED**, per instruction, rather than assuming "Permission + Restriction = Final Access" resolves in the intuitively expected direction (Restriction wins). The general architectural expectation, stated only as a hypothesis, is:

```
Final Access = Permission GRANTED AND NOT Restriction BLOCKED (for that specific target role)
```

This hypothesis is consistent with the plain-language description of Restrictions in-app ("used to limit peer-to-peer interactions... 'Alumni' can not view or message 'Students'" — captured verbatim from the live Roles & Permissions role-list page) but has not been confirmed by directly configuring and testing a conflicting pair.

---

## 14. Media Center Permissions

Five privileges: `PERM-MEDIA-01` (Add/Edit), `02` (View Admin Collection Page), `03` (Pin Community Collection Page), `04` (View Community Collection Page), `05` (Download/Access/Click Content). Plus `ADMIN-PERM-04`, "Who can save content to the media center?" — another instance of the Community-Administration/Privileges-matrix double-gate pattern (§6/§9/§12).

- **Feed** — `PERM-MEDIA-03` (Pin) explicitly operates on Feed content ("Pin Feed content to the Community Collection Page" per its map description), making Media Center partially a curation layer over Feed rather than a fully independent content store.
- **User Profile** — not directly linked in observed data; UNKNOWN whether Media Center content is attributable to/from a user's profile.
- **Community** — the "Community Collection Page" (`03`/`04`) is community-wide and distinct from the "Admin Collection Page" (`02`), which is presumably a private admin-only working view — INFERRED from naming, not independently opened and compared side-by-side. **TO BE CONFIRMED.**
- **Roles** — no live per-role capture was done for Media Center this pass, matching Events (§11). **TO BE CONFIRMED** beyond the general description text and the fact that Viewer holds a "Partial Permission" badge for this group.
- **Notifications** — Media Center is not in the confirmed trigger list (`module-dependency-map.md` row 47). **UNKNOWN** whether adding/pinning content fires any notification.

---

## 15. Career / Company / Fundraising Permissions

All three groups follow the same two-item View/Post shape, plus Career Opportunities adds a third (`PERM-CAREER-03`, Apply):

| Group | Permissions | Feature | Related Notification | Related Module |
|---|---|---|---|---|
| Career Opportunities | `PERM-CAREER-01` View, `02` Post, `03` Apply | Career Opportunities feature toggle | Listed as a Notifications trigger type in `module-dependency-map.md` row 47 (Career Opportunities) | Feed (postings may surface there — UNKNOWN whether cross-posted), Company Directory |
| Company Directory and Services | `PERM-COMPANY-01` View, `02` Post | Company Directory and Services feature toggle | Also a confirmed Notifications trigger type | Career Opportunities (companies may sponsor postings — UNKNOWN, not tested) |
| Fundraising Initiatives | `PERM-FUND-01` View, `02` Post | Fundraising Initiatives feature toggle | Also a confirmed Notifications trigger type | Monetization/Billing — UNKNOWN whether Fundraising Initiatives route through Stripe/Membership Plans the way general Monetization does; not tested this pass, flagged as a gap rather than assumed |

No Role-specific or User-Action-specific behavior beyond View/Post/Apply was observed for these three groups this pass — the brief's requested Permission→Feature→Role→UserAction→RelatedNotification→RelatedModule chain is filled in above only as far as directly supportable; anything beyond that (e.g., exact approval workflow for a submitted opportunity/company/initiative) is **UNKNOWN**, not inferred.

---

## 16. Invitation / Application / Referral / Bulk Invite Permissions

| Group | Permission(s) | Relationship |
|---|---|---|
| Invitations | `PERM-INVITATI-01` Send Invitations | Feeds Manage Invitation (`module-dependency-map.md` row 36); five invite mechanisms documented in `community-management.md` §16 |
| Referrals | `PERM-REFERRAL-01` Send Referrals, `02` View/Approve/Decline Referrals | Distinct queue from Applications (`community-management.md` §21); `02` is the approval-side capability |
| Applications | `PERM-APPLICAT-01` View/Accept/Decline Incoming Requests | Gated at the workflow level by the Join Process Setting (Approval Required) *and*, per the Settings-deep-dive CONFLICT DETECTED finding, independently by Membership Plan join requests (`community-management-settings.md` §4) — meaning Applications has both a Setting-level trigger and this Permission-level review gate |
| Bulk Invite | `PERM-BULK-01` Use Profile Builder & Invitation Tool | The only permission that names a specific tool (Profile Builder) rather than a bare action — ties directly to Field Layouts' Onboarding Form (`community-management.md` §25) since bulk-invited profiles are pre-populated against the same field schema |

**Relationship to User Profile Builder, Invitation, Manage Invitation, Directory, user creation/join workflow** (as the brief specifically asked): the chain is Invitation sent (`PERM-INVITATI-01` or `PERM-BULK-01`) → tracked in Manage Invitation → accepted → user created → appears in Current Users → appears in Directory (BR-009, BR-027). Referrals and Applications are alternate entry points into the same downstream chain (member creation → Directory), differing only in who initiates (member-referred vs. self-applied) and which queue reviews them.

---

## 17. Reporting / Moderation Permissions

| Permission | What it gates |
|---|---|
| `PERM-REPORT-01` View/Access | Access to the Content Moderation Center / Reported Content screen |
| `PERM-REPORT-02` Report | Ability for a member to report a post |
| `PERM-REPORT-03` Hide | Ability to hide posts by a specific user |
| `ADMIN-PERM-09` Who can moderate content? | Community-Administration-level moderation gate (double-gate pattern again, consistent with §6/§9/§12/§14) |
| `PERM-APPROVAL-02` | Access to Content Pending Approval (§7) — a sibling moderation surface, not the same screen as Reported Content |

**Mapping to Reported Content / Pending Approval / Feed / Admin / Notifications / Roles:** Reported Content aggregates flagged posts from Feed **and Spaces** (BR-004, `community-management.md` §14); Content Pending Approval is a structurally separate queue gated by Two-Step Posting rather than by reports (§7). Both are Admin/Moderator-reachable via `PERM-REPORT-01`/`PERM-APPROVAL-02` respectively.

**Special attention to admin UI indicators, as requested:** BR-025 (CONFIRMED business statement) describes a red-dot/count badge on both nav items. This pass again could not verify the badge visually — both the Reported Content and Content Pending Approval queues were empty (0 items) in the live test community, so there was nothing for an indicator to display even if implemented. This is documented as a **UI/notification indicator claim, status TO BE CONFIRMED**, not as a confirmed feature — consistent with how it's carried in `roles-permissions-map.md` §5 and `community-management-rules.md` BR-025.

---

## 18. Profile and User Restrictions

Modeled as **Role → Permission → Restriction → User Access → Visible Information**, per the brief's explicit framing:

1. **Role** — e.g., "Alumni" and "Students" are both roles in the illustrative in-app example.
2. **Permission** — a role may hold general Directory/Profile View access (`PERM-DIRECTOR-01`, `PERM-PROFILES-01`).
3. **Restriction** — a specific `REST-NN` row targets *one piece of information or one interaction* between that role and another specific role: `REST-01` Profile, `REST-02` Resume, `REST-03` Send Messages, `REST-04` Calendly, `REST-05` Email, `REST-06` Phone number.
4. **User Access** — the computed result for a specific user pair.
5. **Visible Information** — what actually renders: a user can have general profile access (can open another member's profile page at all) while specific fields on that page (resume, email, phone, Calendly link) are independently restricted per `REST-02`/`04`/`05`/`06`. This is explicitly a **partial-visibility model**, not an all-or-nothing profile gate — confirmed by the Restrictions matrix having six independently-configurable dimensions rather than one blanket "View Profile" restriction.

**No precedence assumption is made** for how a Restriction interacts with the underlying Directory/Profile permission beyond the general hypothesis already stated in §13 (`Final Access = Permission GRANTED AND NOT Restriction BLOCKED`) — this is the same open architectural question, restated here because it applies identically to Profile Restrictions. **TO BE CONFIRMED** whether, for example, `REST-05` (Cannot View Email of) hides the email field entirely, shows a masked placeholder, or shows an access-denied state if directly linked to — this maps into the general UI-impact question in §24.

`REST-04` (Calendly) additionally depends on the App Store integration being connected (BR-020, `module-dependency-map.md` row 46) — a Restriction that has nothing to restrict until the underlying integration exists, structurally analogous to the Content-Approval/Feed-Post independence finding in §7 (a control that can be configured before its precondition is met).

---

## 19. Offers Permissions

Two privileges: `PERM-OFFERS-01` (View offer), `PERM-OFFERS-02` (Create/Edit offers).

| Chain element | Mapping |
|---|---|
| Feature | Offers feature toggle (`Community Management → Features`) |
| Post | Offers are created as a specific post type — INFERRED from "Offers" appearing alongside other Feed-adjacent content-creation groups; not independently confirmed whether an Offer is a Feed post variant or a fully separate content type. **TO BE CONFIRMED.** |
| Monetization / Billing / Stripe / Membership Plans | Offers are described in the business framing as potentially monetized content; the exact Stripe/Membership Plan linkage (does creating a Paid Offer require Stripe already connected, the same way Membership Plans do — `module-dependency-map.md` row 32) was **not tested this pass.** **TO BE CONFIRMED.** |
| Notifications | Not observed as a distinct Notifications trigger type in the confirmed list (`module-dependency-map.md` row 47) — **UNKNOWN.** |

**Free vs. Paid Offer, and Existing-Post-Monetization vs. New-Post-Offer:** the app's Privileges matrix does not expose a separate permission for Free vs. Paid Offers, or for monetizing an existing post vs. creating a dedicated new Offer — both are governed by the same `PERM-OFFERS-01`/`02` pair as far as directly observed. Whether the underlying workflow itself distinguishes these (e.g., a "Turn into Offer" action on an existing Feed post vs. a dedicated "Create Offer" flow) was **not exercised live this pass** — the Offers screen itself was not opened in this session; this entire section is built from the Privileges-matrix description text captured via `get_page_text`, not from direct navigation into the Offers module. **Mark this section's workflow-level claims (beyond the two permission names/descriptions) as TO BE CONFIRMED in full.**

---

## 20. Website Builder Permission

One privilege: `PERM-WEB-01` (Create Website). Builds directly on the existing, already-confirmed Custom Domain → Website Builder dependency (BR-013, `community-management.md` §10: "Domain not connected" blocking gate observed live) without inventing any new dependency:

```
Custom Domain (connected) ── Enables ──▶ Website Builder feature ── gated by ──▶ PERM-WEB-01 (Create Website)
```

- **Website** — the module this permission directly controls (`community-management.md` §10).
- **Custom Domain** — the confirmed upstream prerequisite (BR-013); `PERM-WEB-01` is meaningless while Domain is unconnected, mirroring the Calendly/`REST-04` pattern in §18 (a permission or restriction that presupposes an integration).
- **Community Management** — Website is reached from the Branding group of Community Management (`community-management.md` §7/§10).
- **Roles/Permissions** — no live per-role capture was done for `PERM-WEB-01` this pass (Website Builder does not carry a badge indicator in the captured Viewer-role badge list — "no badge" was recorded, consistent with either a single-item group rendering no Full/Partial distinction, or Viewer having it unchecked and no badge shown for a fully-unchecked group; **not disambiguated, TO BE CONFIRMED**).

---

## 21. Role → Permission → Feature → Action → Result Model

Reusable worked model, per the brief's own example:

```
Role: Moderator
   │
   ▼
Permission: PERM-FEED-02 (Post) — checked
   │
   ▼
Feature: Feed (Enabled)
   │
   ▼
Action: User attempts "Create Post"
   │
   ▼
Result: IF Two-Step Posting = Off  → Post published immediately
        IF Two-Step Posting = On AND PERM-APPROVAL-01 checked → Post published immediately
        IF Two-Step Posting = On AND PERM-APPROVAL-01 unchecked → Post enters Pending Approval queue
```

A second worked example, using the Viewer-role live ground truth captured this pass:

```
Role: Viewer
   │
   ▼
Permission: PERM-FEED-02 (Post) — UNCHECKED
   │
   ▼
Feature: Feed (Enabled)
   │
   ▼
Action: User attempts "Create Post"
   │
   ▼
Result: Action unavailable — no Create Post control reachable for this role
        (PERM-APPROVAL-01 being checked for Viewer is moot, since Post itself is denied — §7 finding)
```

This template is intended to be reused for any future feature documented in this knowledge base, per `../../CLAUDE.md`'s per-module analysis order.

---

## 22. Permission Decision Logic (Conceptual)

```
1. Is the Feature enabled for this community?
       NO  → Action unavailable. Module/UI hidden entirely (§24: Hidden UI).
       YES → continue
2. Does the user's Role have the required Permission/Privilege checked?
       NO  → Action unavailable. UI likely hidden or disabled (§24) — exact behavior TO BE CONFIRMED per permission.
       YES → continue
3. Is there a Restriction blocking this specific action against the specific target (peer-to-peer cases only)?
       YES → Action blocked for that target, even though the general Permission is granted (hypothesis, §13/§18 — TO BE CONFIRMED)
       NO  → continue
4. Is Additional Approval Required (e.g., Two-Step Posting, join-request approval)?
       YES → Action succeeds but result is routed to a pending/approval state rather than immediate effect
       NO  → continue
5. Final User Action: allowed, executed immediately.
```

**This model is explicitly labeled conceptual, not fully confirmed end-to-end.** Steps 1, 2, and 4 are each independently OBSERVED/CONFIRMED for at least one concrete case in this document (Feed Feature toggle, Feed Post privilege, Two-Step Posting). Step 3 (Restriction precedence) is a stated hypothesis, not a tested behavior — see §13. No case in this pass tested all four gates simultaneously against one single action; the model above is a synthesis of separately-confirmed pieces, not a single end-to-end observed trace. Treat it as the reusable shape for future modules' analysis, not as a fully verified state machine for this one.

---

## 23. Permission → Notification Relationship

Per explicit instruction, no answer is assumed here — this section states the open questions plainly:

- **Should a user who cannot comment (`PERM-FEED-04` unchecked) still receive comment notifications on posts they can see?** UNKNOWN — not tested. The Notifications trigger registry (`notification-architecture.md`) configures triggers by content type and recipient scope (All Members / By Role / Only Super Admin, per `module-dependency-map.md` row 48), not by whether the recipient individually holds the corresponding action permission. This suggests notification delivery may be entirely independent of the Comment permission — but this is an inference from the *configuration surface's shape*, not a confirmed runtime behavior. **TO BE CONFIRMED.**
- **If a user loses a permission (e.g., a role change removes `PERM-FEED-02`), do they also lose visibility into notifications already generated by that permission's prior use (e.g., replies to a post they made while they still had Post access)?** UNKNOWN — no role-change-then-notification-check sequence was tested this pass.
- **Does `PERM-APPROVAL-02` (access to the approval queue) gate whether a role receives the Pending-Approval badge/notification (BR-025), or is the badge shown to all Admin-level roles regardless of this specific checkbox?** UNKNOWN — the badge itself could not be observed at all this pass (empty queues), so this question could not even be partially tested.
- **General structural observation (not an answer):** the Notifications recipient-scope options (All Community Members / By User Role / Only Super Admin — VERIFIED in the Settings deep-dive) operate at the *Role* level, the same layer Permissions operate at — meaning it is architecturally plausible that "By User Role" notification scoping and Privileges-matrix permission scoping are two independently-configured systems that happen to both key off Role, rather than one driving the other. This is offered as a hypothesis for future testing, tagged **UNKNOWN**, not as a conclusion.

None of the above is asserted as CONFIRMED or OBSERVED behavior. This section exists to enumerate the question precisely for a future Notifications-focused pass (which, per the standing instruction, does not begin now).

---

## 24. Permission → UI Impact

Three distinct UI states are possible when a permission is not granted, and the brief explicitly asks that they be told apart rather than conflated:

| State | Definition | Confirmed examples this pass |
|---|---|---|
| **Hidden UI** | The control/menu item/nav entry does not render at all — no visual trace it exists | A disabled *Feature* removes its nav item and Privileges group entirely (BR-001) — this is a Feature-level hide, confirmed. At the individual-permission level (e.g., a single unchecked Privilege hiding one button), **not independently confirmed this pass** — INFERRED as the likely pattern based on the Feature-level behavior, but not verified for a granular permission. |
| **Visible but disabled** | The control renders (e.g., greyed out) but cannot be clicked/submitted | Not directly observed this pass for any specific permission — **UNKNOWN** whether this state is used anywhere in the app, or whether the app exclusively uses Hidden UI and Access-Denied instead. |
| **Visible but access-denied** | The control or destination screen renders, but attempting the action or navigating to it produces an explicit denial | Not directly observed this pass — **UNKNOWN.** |

**Coverage of the requested categories, honestly stated:** menu visibility and navigation-item presence were observed only at the Feature level (BR-001), not stress-tested at the individual-Privilege-row level this pass (e.g., logging in *as* a Viewer-role user and checking whether the Feed "Create Post" button is hidden vs. disabled vs. present-but-denied was not performed — all Viewer-role checkbox data this pass was captured from the *admin-side* Edit Privileges configuration screen, not from a live Viewer-role session). **This is a significant gap, flagged explicitly:** the entire Feed/Content-Approval "live ground truth" in §6/§7 describes what is *configured* for Viewer, not what a logged-in Viewer *sees*. Confirming the actual Hidden/Disabled/Denied distinction requires a second test pass logged in as a non-Admin role. **Recommended as a concrete next verification step** (see closing note).

Admin/approval/moderation controls (Content Pending Approval, Reported Content) were confirmed to exist as full navigable screens for the Admin account used this pass — no denial state was observed because the admin account has both `ADMIN-PERM-09` and `PERM-APPROVAL-02` implicitly. Whether a non-Admin role attempting direct URL access to `/community-management/reported-content` sees Hidden, Disabled, or Denied was **not tested** — same gap as above.

---

## 25. QA Impact Matrix (High-Level Categories — No Test Cases Yet)

| Category | What to design coverage for |
|---|---|
| Role-based access | Every `PERM-<GROUP>-NN` and `ADMIN-PERM-NN` item, across every role (default and custom), both checked and unchecked states |
| Permission enabled/disabled | Toggle a single privilege for a role and verify the corresponding UI/action change (currently only Viewer/Feed and Viewer/Content-Approval have any live baseline — §6/§7) |
| Feature + Permission combinations | A Feature disabled should remove its Privileges group entirely (BR-001) — verify this holds for every one of the 32 groups, not only Feed (only Feed was spot-checked structurally this pass) |
| Restriction enabled/disabled | Configure each of the 6 `REST-NN` rows between a live role pair and verify the Permission-vs-Restriction precedence hypothesis in §13/§18 |
| Admin / default / custom role | Verify behavior is identical in kind (if not in checked state) for a newly-created custom role vs. the four default roles |
| Logged-in / logged-out | Not directly relevant to most Privileges-matrix items (member-only), but relevant to the Community-Administration set's interaction with non-member Settings gates (§6, §8, §20) |
| Member / non-member | The two-tier pattern repeated across Feed, Directory, Spaces: Settings gates non-members before Permissions ever apply to members |
| Cross-module regression | Changing one role's permission set should be checked against every module that role touches — the double-gate pattern (§6/§9/§12/§14/§17) means a regression could hide in either the Community-Administration screen or the Privileges matrix independently |
| UI visibility (Hidden vs. Disabled vs. Denied) | Per §24 — currently the single largest untested gap; recommend this as the first concrete follow-up test pass |
| Direct URL access | For every screen gated by a permission (Content Pending Approval, Reported Content, Roles & Permissions, Edit Privileges), verify direct-URL navigation by an unauthorized role is actually blocked, not just nav-hidden |
| API / access-control behavior | Not observable from the browser-only QA pass performed so far — **UNKNOWN**, would require network-tab/API-level testing (`read_network_requests` was available but not used for this purpose this pass) |

---

## 26. Business Rules — Permissions (`CM-PERM-NNN`)

| Rule ID | Business Rule | Source | Affected Module | Condition | Expected Outcome | Status |
|---|---|---|---|---|---|---|
| CM-PERM-001 | Feed posting is gated both by the Community-Administration capability (`ADMIN-PERM-01`) and by the Privileges-matrix Post checkbox (`PERM-FEED-02`) as two separately configured controls | Community Management → Permissions, Roles & Permissions → Set Permissions | Feed | Both surfaces exist and were observed configured independently | Precedence/interaction between the two is undefined without further testing | NEEDS CONFIRMATION |
| CM-PERM-002 | A role can hold the Content Approval "post without approval" bypass (`PERM-APPROVAL-01`) while lacking the underlying Feed Post privilege (`PERM-FEED-02`), with no auto-sync or visual dependency indicator between the two checkboxes | Roles & Permissions → Set Permissions | Feed, Content Approval | Observed live for Viewer role: Post unchecked, "post without approval" checked | The bypass privilege is functionally moot until Post is also granted; app does not warn or grey out | NEEDS CONFIRMATION (intentional vs. oversight) |
| CM-PERM-003 | The "Full Permission" / "Partial Permission" badge shown per group on the Edit Privileges screen is a computed UI summary (all sub-items checked vs. some checked), not a separately stored value | Roles & Permissions → Set Permissions (Edit Privileges screen) | All 32 Privileges groups | A role's checkbox state within a group | Badge text updates to reflect the checkbox count within that group | INFERRED (not stress-tested for independent functional effect) |
| CM-PERM-004 | "Advanced Permissions" is not a separate hidden permission set; it is a same-tab navigation link from the Permissions screen to the Roles & Permissions role list | Community Management → Permissions | Roles & Permissions | User clicks "Advanced Permissions" | Navigates to `/community-management/user-role`, listing roles with Set Permissions/Set Restrictions actions | VERIFIED 2026-08-25 |
| CM-PERM-005 | The In-App Messaging Privilege (`PERM-MSG-01`) is a single combined Send/Receive checkbox, not independently split controls for sending vs. receiving | Roles & Permissions → Set Permissions | In-App Messaging | Observed in the live Edit Privileges screen | Send and Receive cannot be independently permissioned at the Privileges-matrix level; only the Restrictions matrix (`REST-03`) offers a send-specific block, and only peer-to-peer | OBSERVED |
| CM-PERM-006 | Restrictions operate on six independent dimensions of a profile/interaction (Profile, Resume, Messages, Calendly, Email, Phone) rather than one blanket profile-visibility switch | Roles & Permissions → Set Restrictions | Directory, Profiles, In-App Messaging, App Store | A Restriction is configured for one of the six `REST-NN` types | Only that specific dimension is blocked between the two roles; all other access remains governed by the underlying Permission | OBSERVED (six independently listed restriction types) |
| CM-PERM-007 | Restriction precedence over an otherwise-granted Permission is assumed by the in-app description of Restrictions' purpose, but has not been directly tested against a live conflicting configuration | Roles & Permissions → Set Restrictions / Set Permissions | All modules with both a Permission and a Restriction dimension (Directory/Profile, In-App Messaging) | A role holds both the general Permission and is targeted by a relevant Restriction from another role | Hypothesized: `Final Access = Permission GRANTED AND NOT Restriction BLOCKED` | TO BE CONFIRMED |

Per Rule 4 in `../README.md`, these use this file's own `CM-<AREA>-NNN` sequence (mirroring `CM-SET-001`–`008` in `community-management-settings.md`) rather than the flat `BR-xxx` table, since they were discovered while producing this dedicated deep-dive file.

---

## 27. Consolidated Unknown / TO BE CONFIRMED / NEEDS CONFIRMATION Register

1. Feed double-gate precedence between `ADMIN-PERM-01` and `PERM-FEED-02` (§6, CM-PERM-001).
2. Whether "Add/View Comments" being a single checkbox means disabling it removes the ability to comment only, or to see comments at all (§6).
3. Content Visibility (Setting) vs. Feed View (Permission) precedence order — which gate is actually evaluated first (§6, §8).
4. Whether Two-Step Posting's off-state truly makes all Content Approval checkboxes moot — not re-tested with the toggle flipped on (§7).
5. Submitter-side notification behavior on post approval/decline (§7, §23).
6. Reported/Pending-Approval badge existence and behavior — unverifiable this pass, both queues empty (§7, §17, BR-025).
7. The 33-vs-32 permission-group count discrepancy from the task brief (§5).
8. Whether Advanced Search's custom filters are gated specifically by `PERM-DIRECTOR-03` and not `02` (§8).
9. `ADMIN-PERM-11/12/13` vs. their corresponding `PERM-CM-NN` items — summary view or independent gate (§9).
10. Whether "Save" content interaction is implemented via Media Center rather than a native Feed bookmark (§10).
11. Whether Event Registration and viewing the attendee list are independently usable (§11).
12. Whether Spaces have their own independently-overridable permission set (ties to the still-unlocated per-Space override screen, BR-010) (§12).
13. Permission-vs-Restriction precedence, generally (§13, §18, CM-PERM-007) — the single most consequential open question in this pass, since it affects Messaging, Directory, and Profile simultaneously.
14. Media Center Admin Collection Page vs. Community Collection Page distinction (§14).
15. Whether Media Center or Spaces actions fire any notification trigger (§12, §14).
16. Career/Company/Fundraising cross-posting and Monetization/Stripe linkage (§15).
17. Whether Offers are a Feed-post variant or a separate content type, and the Free/Paid and existing-post/new-post distinctions within Offers (§19) — this entire module was not directly navigated this pass.
18. Website Builder's per-role assignment and badge behavior (§20).
19. The full Permission Decision Logic model (§22) is a synthesis, not an end-to-end tested trace.
20. All three Permission→Notification questions in §23.
21. The Hidden-UI vs. Visible-but-disabled vs. Visible-but-access-denied distinction (§24) — **not tested from a non-Admin logged-in session anywhere in this pass.** Every "live ground truth" checkbox capture in this document reflects the *admin configuration screen*, not an actual restricted user's experience.
22. API/access-control-level enforcement, as opposed to UI-level (§25) — no network-level testing was performed.

---

## Recommended Next Documentation Step

Two candidates, not ranked by the user's own numbered order but by dependency:

1. **A verification-focused follow-up pass logged in as a non-Admin role** (Viewer or Contributor), specifically to close item 21 above (Hidden/Disabled/Denied) and item 13 (Restriction precedence) — these are the two findings with the broadest blast radius across every other module documented so far, including modules not yet written up.
2. **Per the standing per-module order in `../../CLAUDE.md`,** the next *new* module stage is **Roles** (Community Management → Permissions → **Roles** → Users → Features → Business Rules → Notifications → Admin/Moderation → Cross-Module Dependencies → Knowledge Graph → QA Impact) — i.e., a dedicated Roles deep-dive (role creation/deletion mechanics, the Owner super-role's exact behavior, custom-role lifecycle) is the next module-sequence stage, distinct from the verification pass above.

**Explicit confirmation per the standing instruction: Notifications has NOT been started as a dedicated module stage in this pass.** Permission→Notification *relationships* were analyzed only insofar as they touch Permissions (§23), which is within scope of this file; the Notifications module itself (trigger-by-trigger deep dive, delivery mechanics, ESP behavior) remains untouched beyond what already existed in `notification-architecture.md` before this pass began.

---

## Changelog

- **2026-08-25:** Initial creation. Full 30-section Community Management → Permissions deep dive, covering the Permission Model hierarchy, the three permission surfaces (Community-Administration/Privileges/Restrictions), per-group analysis for all requested areas (Feed, Two-Step Posting, Directory, Community Management admin capabilities, Content Interaction, Events, Spaces, Messaging/Restrictions, Media Center, Career/Company/Fundraising, Invitations/Applications/Referrals/Bulk Invite, Reporting/Moderation, Profile Restrictions, Offers, Website Builder), the reusable Role→Permission→Feature→Action→Result model, the conceptual Permission Decision Logic model, Permission→Notification and Permission→UI Impact analyses, a QA Impact category matrix, and business rules `CM-PERM-001`–`007`.
