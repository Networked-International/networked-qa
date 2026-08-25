# Roles & Permissions Map

**Parent:** [`../README.md`](../README.md) · **Referenced by:** [`CLAUDE.md`](../../CLAUDE.md), [`../modules/community-management.md`](../modules/community-management.md) §22, [`knowledge-graph.md`](knowledge-graph.md), [`../business-rules/community-management-rules.md`](../business-rules/community-management-rules.md)

**This is the single source of truth for permission terminology.** Every other document must reference this file rather than re-listing permissions. If a permission name here ever needs to change, change it here only.

**Classification key:** CONFIRMED (explicitly provided by the business) · OBSERVED (seen directly in the QA application UI) · INFERRED (reasonable interpretation, not explicitly verified) · UNKNOWN (not yet investigated) · TO BE CONFIRMED (needs Product/Business sign-off).

**2026-08-25 update — stable Permission IDs added.** Every row in Sections 2–4 now carries a permanent ID (`ADMIN-PERM-NN` for Section 2, `PERM-<GROUP>-NN` for Section 3, `REST-NN` for Section 4), added while producing the Permissions deep dive at [`../modules/community-management-permissions.md`](../modules/community-management-permissions.md). These IDs are referenced throughout that file and are now permanent — never renumber or reassign one once published, even if the underlying permission is renamed in-app (note the rename here and keep the ID).

---

## 1. How Permissions Work — Structural Facts (OBSERVED)

- Permissions are granted **per Role**, not per user. A user's access is entirely a function of the Role(s) assigned to them in a given community.
- Default roles observed in live data: **Owner, Admin, Moderator, Contributor, Viewer**. Owner does not appear as an editable row in the Roles & Permissions screen — it behaves as a fixed, non-editable super-role (OBSERVED existence of the pattern; role's exact behavior TO BE CONFIRMED).
- Communities can add **custom roles** ("+ Add Role") beyond the five defaults (OBSERVED: button present). Whether a custom role can be deleted was not tested (UNKNOWN).
- Every role carries **two independent, separately configured sets**:
  1. **Permissions / Privileges** — what the role *can do* (the large matrix in Section 3 below).
  2. **Restrictions** — what the role is *blocked from seeing/doing to another specific role* (Section 4 below). This is a pairwise (role-to-role) rule, not a single-role capability.
- A smaller, separate list of **community-administration capabilities** also exists directly on the Community Management → Permissions screen (Section 2). This is distinct from the large per-feature Privileges matrix reached via Roles & Permissions → Set Permissions, though both are "permissions" in the everyday sense. Keeping them in separate sections below preserves this distinction rather than merging them.
- Sample role-permission counts observed in one community (illustrative only, **not a fixed rule** — counts will differ per community): Admin 87, Moderator 78, Contributor 58, Viewer 41.
- "Global Setting" banner: permission assignment is community-wide by default; Spaces **may** carry their own override (TO BE CONFIRMED — the per-Space screen itself was not located).

---

## 2. Community-Administration Permissions (Community Management → Permissions screen)

These are cross-cutting administrative capabilities, each assignable "By User Role," observed directly in the QA app for the sample community:

| Permission ID | Module / Feature | Permission | What it controls | Affected User (role assignment observed in sample) | Status |
|---|---|---|---|---|---|
| ADMIN-PERM-01 | Feed | Who can post content? | Ability to publish a post to Feed | Contributor, Moderator, Admin | OBSERVED |
| ADMIN-PERM-02 | Feed | Enable Two Step Posting | Whether posts require admin approval before publishing (independent on/off toggle, not role-scoped) | All roles subject to the toggle | OBSERVED |
| ADMIN-PERM-03 | Feed | Who can add likes and comments to posts? | Ability to like/comment | All Community Members | OBSERVED |
| ADMIN-PERM-04 | Media Center | Who can save content to the media center? | Ability to upload/save into Media Center | Moderator, Admin | OBSERVED |
| ADMIN-PERM-05 | Spaces | Who can create Spaces? | Ability to create a new Space (sub-community) | Moderator, Admin | OBSERVED |
| ADMIN-PERM-06 | Huddle / Webinar | Who can start live videos and conferences? | Ability to start live broadcast/video conferencing | Contributor, Moderator, Admin | OBSERVED |
| ADMIN-PERM-07 | Invitations | Who can invite people to join the community? | Ability to send community invites | Moderator, Admin | OBSERVED |
| ADMIN-PERM-08 | Community Profile | Who can edit the community profile page? | Ability to edit the public Community Profile | Moderator, Admin | OBSERVED |
| ADMIN-PERM-09 | Content Moderation | Who can moderate content? | Ability to review/action reported or flagged content | Moderator, Admin | OBSERVED |
| ADMIN-PERM-10 | Spaces | Who can pin Spaces to the menu? | Ability to pin a Space to the left vertical menu | Moderator, Admin | OBSERVED |
| ADMIN-PERM-11 | User Management | Who can manage users? | Ability to approve join requests, add/remove members, manage invitations and referrals | Moderator, Admin | OBSERVED |
| ADMIN-PERM-12 | Community Settings | Who can adjust community settings? | Ability to change General/Settings/Permissions/Notifications/Features/Lock Screen configuration | Admin only | OBSERVED |
| ADMIN-PERM-13 | Roles & Permissions | Who can access user roles and advanced permissions? | Ability to create roles and edit the full Privileges/Restrictions matrix | Admin only | OBSERVED |
| ADMIN-PERM-14 | — | Advanced Permissions | **Resolved 2026-08-25:** this is a link/shortcut, not a separate hidden permission set — it navigates to the Roles & Permissions role list (`/community-management/user-role`), the same screen reached via the "Roles & Permissions" nav item, listing each role with its own "Set Permissions" (→ Section 3) and "Set Restrictions" (→ Section 4) actions | N/A — not itself a permission | VERIFIED 2026-08-25 |

---

## 3. Full Privileges Matrix (Roles & Permissions → Set Permissions)

This is the authoritative, per-feature permission list for the entire application, observed directly in the QA app ("Edit Privileges" screen). Terminology is preserved exactly as it appears in-app. **"Affected User" is role-configurable per community** — any role (default or custom) can be granted any of these; no fixed role is hard-wired to a permission at the platform level unless noted otherwise in Section 2 above. Treat "Affected User" below as "OBSERVED: assignable to any role via Set Permissions" unless a specific default is called out.

| Permission ID | Module / Feature (Privilege Group) | Permission (Sub-action) | What it controls | Affected User | Status |
|---|---|---|---|---|---|
| PERM-CWM-01 | Community Welcome Message | View | View the community welcome message | Role-configurable | OBSERVED |
| PERM-CWM-02 | Community Welcome Message | Create/Edit | Create/edit the community welcome message | Role-configurable | OBSERVED |
| PERM-CGE-01 | Community Guidelines and Expectations | View | View community guidelines | Role-configurable | OBSERVED |
| PERM-CGE-02 | Community Guidelines and Expectations | Create/Edit | Create/edit community guidelines | Role-configurable | OBSERVED |
| PERM-WEBINAR-01 | Webinar | Create Live | Create and invite people to a huddle/live session | Role-configurable | OBSERVED |
| PERM-WEBINAR-02 | Webinar | Join Live | Join a hosted huddle/live session | Role-configurable | OBSERVED |
| PERM-CQI-01 | Community Questions and Interests | View | View onboarding questions/interests | Role-configurable | OBSERVED |
| PERM-CQI-02 | Community Questions and Interests | Create/Edit | Create/edit onboarding questions/interests | Role-configurable | OBSERVED |
| PERM-FEED-01 | Feed | View | View general Feed content (updates, photos, videos, articles, files) | Role-configurable | OBSERVED |
| PERM-FEED-02 | Feed | Post | Post general content to Feed | Role-configurable | OBSERVED |
| PERM-FEED-03 | Feed | Add "Likes" | Like Feed content | Role-configurable | OBSERVED |
| PERM-FEED-04 | Feed | Add/View "Comments" | Comment on Feed content | Role-configurable | OBSERVED |
| PERM-FEED-05 | Feed | Share | Share content to external Networked communities | Role-configurable | OBSERVED |
| PERM-FEED-06 | Feed | Filter | Filter Feed content | Role-configurable | OBSERVED |
| PERM-DIRECTOR-01 | Directory | View | View people in the community | Role-configurable | OBSERVED |
| PERM-DIRECTOR-02 | Directory | Basic Search | Conduct basic Directory search | Role-configurable | OBSERVED |
| PERM-DIRECTOR-03 | Directory | Advanced Search | Conduct advanced Directory search | Role-configurable | OBSERVED |
| PERM-CM-01 | Community Management | Remove People | Remove people from the community | Role-configurable | OBSERVED |
| PERM-CM-02 | Community Management | Block People | Block people in the community | Role-configurable | OBSERVED |
| PERM-CM-03 | Community Management | Manage User Roles | Move users between roles (e.g., Student → Alumni) | Role-configurable | OBSERVED |
| PERM-CM-04 | Community Management | Change Features | Modify which Features are enabled | Role-configurable | OBSERVED |
| PERM-CM-05 | Community Management | Change User Roles | Add/remove/reassign the community's User Roles themselves | Role-configurable | OBSERVED |
| PERM-CM-06 | Community Management | Change Privileges | Modify the Privileges matrix (this table) | Role-configurable | OBSERVED |
| PERM-CM-07 | Community Management | Change Restrictions | Modify the Restrictions matrix (Section 4) | Role-configurable | OBSERVED |
| PERM-CM-08 | Community Management | Change Community Color | Modify community branding color | Role-configurable | OBSERVED |
| PERM-CM-09 | Community Management | Change Community Email Notifications | Modify email notification settings | Role-configurable | OBSERVED |
| PERM-CM-10 | Community Management | Change Third Party Tools | Manage App Store integrations | Role-configurable | OBSERVED |
| PERM-SPACES-01 | Spaces | Pin Space to Menu | Pin a Space to the left navigation | Role-configurable | OBSERVED |
| PERM-SPACES-02 | Spaces | View | View Spaces and request to join | Role-configurable | OBSERVED |
| PERM-SPACES-03 | Spaces | Create | Create a new Space | Role-configurable | OBSERVED |
| PERM-AOH-01 | Ask and Offer Help | View: I'm looking for an intro | View these posts | Role-configurable | OBSERVED |
| PERM-AOH-02 | Ask and Offer Help | Post: I'm looking for an intro | Post this request type | Role-configurable | OBSERVED |
| PERM-AOH-03 | Ask and Offer Help | View: I'm looking for advice | View these posts | Role-configurable | OBSERVED |
| PERM-AOH-04 | Ask and Offer Help | Post: I'm looking for advice | Post this request type | Role-configurable | OBSERVED |
| PERM-AOH-05 | Ask and Offer Help | View: I'm looking for a recommendation | View these posts | Role-configurable | OBSERVED |
| PERM-AOH-06 | Ask and Offer Help | Post: I'm looking for a recommendation | Post this request type | Role-configurable | OBSERVED |
| PERM-AOH-07 | Ask and Offer Help | View: I'm looking for help | View these posts | Role-configurable | OBSERVED |
| PERM-AOH-08 | Ask and Offer Help | Post: I'm looking for help | Post this request type | Role-configurable | OBSERVED |
| PERM-AOH-09 | Ask and Offer Help | View: I'm giving kudos | View kudos posts | Role-configurable | OBSERVED |
| PERM-AOH-10 | Ask and Offer Help | Post: I'm giving kudos | Give kudos | Role-configurable | OBSERVED |
| PERM-EVENTS-01 | Events | View | View events | Role-configurable | OBSERVED |
| PERM-EVENTS-02 | Events | Post | Post/create an event | Role-configurable | OBSERVED |
| PERM-EVENTS-03 | Events | Register (RSVP) | Register for an event | Role-configurable | OBSERVED |
| PERM-EVENTS-04 | Events | View Going, Interested, Invited Lists | View event attendee lists | Role-configurable | OBSERVED |
| PERM-POLLS-01 | Polls and Surveys | Create | Create a poll/survey | Role-configurable | OBSERVED |
| PERM-POLLS-02 | Polls and Surveys | View/Respond | View/respond to a poll/survey | Role-configurable | OBSERVED |
| PERM-MSG-01 | In-App Messaging | Send/Receive Messages | Send/receive in-app messages (subject to Restrictions, Section 4) | Role-configurable | OBSERVED |
| PERM-MEDIA-01 | Media Center | Add/Edit | Add/edit Media Center content | Role-configurable | OBSERVED |
| PERM-MEDIA-02 | Media Center | View Admin Collection Page | View saved/collected content | Role-configurable | OBSERVED |
| PERM-MEDIA-03 | Media Center | Pin Community Collection Page | Pin Feed content to the Community Collection Page | Role-configurable | OBSERVED |
| PERM-MEDIA-04 | Media Center | View Community Collection Page | View the Community Collection Page | Role-configurable | OBSERVED |
| PERM-MEDIA-05 | Media Center | Download/Access/Click Content | Download/access media files | Role-configurable | OBSERVED |
| PERM-ANALYTIC-01 | Analytics | View/Access | View/access community Analytics | Role-configurable | OBSERVED |
| PERM-CAREER-01 | Career Opportunities | View | View career opportunities | Role-configurable | OBSERVED |
| PERM-CAREER-02 | Career Opportunities | Post | Post a career opportunity | Role-configurable | OBSERVED |
| PERM-CAREER-03 | Career Opportunities | Apply | Apply to a career opportunity | Role-configurable | OBSERVED |
| PERM-COMPANY-01 | Company Directory and Services | View | View companies/services | Role-configurable | OBSERVED |
| PERM-COMPANY-02 | Company Directory and Services | Post | Post a company/service | Role-configurable | OBSERVED |
| PERM-FUND-01 | Fundraising Initiatives | View | View fundraising initiatives | Role-configurable | OBSERVED |
| PERM-FUND-02 | Fundraising Initiatives | Post | Post a fundraising initiative | Role-configurable | OBSERVED |
| PERM-INVITATI-01 | Invitations | Send Invitations | Invite people to join the community | Role-configurable | OBSERVED |
| PERM-REFERRAL-01 | Referrals | Send Referrals | Refer people to join | Role-configurable | OBSERVED |
| PERM-REFERRAL-02 | Referrals | View/Approve/Decline Referrals | Review referral submissions | Role-configurable | OBSERVED |
| PERM-APPLICAT-01 | Applications | View/Accept/Decline Incoming Requests | Review join requests | Role-configurable | OBSERVED |
| PERM-BULK-01 | Bulk Invite | Use Profile Builder & Invitation Tool | Pre-populate profiles and send bulk invitations | Role-configurable | OBSERVED |
| PERM-CURL-01 | Community URL (Log In and Sign Up) | View/Share | View/share the community's login & apply link | Role-configurable | OBSERVED |
| PERM-REPORT-01 | Report Content | View/Access | View/access the Content Moderation Center | Role-configurable | OBSERVED |
| PERM-REPORT-02 | Report Content | Report | Report a post that violates guidelines | Role-configurable | OBSERVED |
| PERM-REPORT-03 | Report Content | Hide | Hide posts by a specific user | Role-configurable | OBSERVED |
| PERM-FEEDBACK-01 | Community Feedback Center | Send Feedback | Submit feedback | Role-configurable | OBSERVED |
| PERM-FEEDBACK-02 | Community Feedback Center | View/Respond to the Feedbacks | Review and respond to feedback | Role-configurable | OBSERVED |
| PERM-PROFILES-01 | Profiles | Edit | Edit Community Profile details (name, logo, description, etc.) | Role-configurable | OBSERVED |
| PERM-APPROVAL-01 | Content Approval | Should be allowed to post without approval | Bypass Two-Step Posting for this role | Role-configurable | OBSERVED |
| PERM-APPROVAL-02 | Content Approval | Should be allowed to access approval tool | Access the Content Pending Approval queue | Role-configurable | OBSERVED |
| PERM-HUDDLE-01 | Huddle | Create Huddle | Create and invite people to a huddle | Role-configurable | OBSERVED |
| PERM-HUDDLE-02 | Huddle | Join Huddle | Join a hosted huddle | Role-configurable | OBSERVED |
| PERM-COURSES-01 | Courses | View | View course content | Role-configurable | OBSERVED |
| PERM-COURSES-02 | Courses | Create | Create course content | Role-configurable | OBSERVED |
| PERM-NEWSLETT-01 | Newsletter | Create | Create a newsletter | Role-configurable | OBSERVED |
| PERM-NEWSLETT-02 | Newsletter | View | View newsletters | Role-configurable | OBSERVED |
| PERM-FOLLOW-01 | Member Following | View follow stats | See follower/following counts on profiles | Role-configurable | OBSERVED |
| PERM-FOLLOW-02 | Member Following | Follow members | Follow another member | Role-configurable | OBSERVED |
| PERM-OFFERS-01 | Offers | View offer | View/browse Offers | Role-configurable | OBSERVED |
| PERM-OFFERS-02 | Offers | Create/Edit offers | Create, publish, and edit Offers | Role-configurable | OBSERVED |
| PERM-WEB-01 | Website Builder | Create Website | Build/publish the community website (also gated by Domain — see `settings-dependency-map.md`) | Role-configurable | OBSERVED |

> Note on Huddle vs. Webinar: both appear as separate Privilege groups with the identical Create/Join pattern. This was preserved as observed rather than merged, since the source UI treats them as two distinct groups (Webinar under "Create Live/Join Live," Huddle under "Create Huddle/Join Huddle").

---

## 4. Restrictions Matrix (Roles & Permissions → Set Restrictions)

Restrictions are **peer-to-peer** rules between two roles — "people who belong to a certain User Role can not view or message people who belong to another User Role" (in-app example given: "Alumni" cannot view or message "Students"). This is structurally different from Section 3: it is not "can Role X do Y," it is "can Role X do Y **to a member of Role Z**."

| Restriction ID | Restriction | What it blocks | Scope | Status |
|---|---|---|---|---|
| REST-01 | Cannot View Profile of | Viewing another role's profile page | Role A → Role B (configurable pair) | OBSERVED |
| REST-02 | Cannot View Resume of | Viewing another role's resume | Role A → Role B | OBSERVED |
| REST-03 | Cannot Send Messages to | Sending in-app messages to another role | Role A → Role B | OBSERVED |
| REST-04 | Cannot View Calendly of | Viewing another role's connected Calendly booking link | Role A → Role B (requires Calendly to be connected via App Store — see `module-dependency-map.md`) | OBSERVED |
| REST-05 | Cannot View Email of | Viewing another role's email address | Role A → Role B | OBSERVED |
| REST-06 | Cannot View Phone number of | Viewing another role's phone number | Role A → Role B | OBSERVED |

---

## 5. Open Items

- Exact per-role assignment of the 85 Privileges-matrix items is community-specific and was not exhaustively captured for every role (sample counts only, plus a full Viewer-role Feed/Content-Approval spot-check on 2026-08-25 — see `../modules/community-management-permissions.md` §6/§7) — TO BE CONFIRMED per community/role when documenting a specific feature.
- ~~Whether "Advanced Permissions" contains additional items beyond Sections 2–4~~ — **RESOLVED 2026-08-25**: it is a navigation shortcut to the Roles & Permissions role list, not a separate permission set. See ADMIN-PERM-14 above.
- Whether Restrictions can be scoped per-Space in addition to community-wide — TO BE CONFIRMED.
- Whether a custom Role can be deleted after creation — UNKNOWN.
- **New 2026-08-25:** whether the "Full Permission" / "Partial Permission" badge shown per group on the Edit Privileges screen is purely a UI summary (all sub-items checked vs. some) or has any functional effect of its own — believed to be summary-only (INFERRED), not independently stress-tested.
- **New 2026-08-25:** a role can hold a Content Approval sub-permission (e.g., "Should be allowed to post without approval") that is functionally moot because the same role lacks the underlying Feed "Post" privilege (observed live for Viewer: Post unchecked, yet "post without approval" checked) — the app does not appear to auto-sync or grey out logically-dependent checkboxes across groups. NEEDS CONFIRMATION whether this is intentional or an oversight worth flagging to the product owner.
- **New 2026-08-25:** the admin badge/count indicator for Reported Content and Content Pending Approval (BR-025) could not be verified this pass either — both queues were empty (0 items) in the live test community, so no indicator had anything to display.
- **New 2026-08-25 (Notifications pass):** whether a permission's absence (e.g., lacking `PERM-FEED-01` View) suppresses the corresponding notification to that role's holders is unresolved — see [`../modules/community-management-notifications.md`](../modules/community-management-notifications.md) §14, the single highest-leverage open question from that pass. Also unresolved: whether `REST-03` (Cannot Send Messages to) blocks a chat message before or after its notification event fires — see that file's §15.
- **New 2026-08-25 (Features pass):** three features — Automated Content Moderation, Branded Emails, Monetization — have no corresponding group anywhere in Section 3's Privileges matrix, confirmed by direct comparison against the full 32-feature Features-screen inventory (CM-FEATURE-006, see [`../modules/community-management-features.md`](../modules/community-management-features.md) §12). These three appear to be system-level or admin-configured-elsewhere toggles rather than role-configurable features; whether they are gated some other way entirely is UNKNOWN. Also unresolved from that pass: whether a Feature-level disable clears an already-granted Privileges-matrix permission outright or leaves it dormant pending re-enable — see that file §4/§15.
