# CLAUDE.md — Networked Application Knowledge Base (Master Entry Point)

**Purpose of this file:** this is the entry point and source of truth for how the knowledge base is organized — not a place for feature-level detail. If you are looking for exactly what a screen does, a full permission list, or a specific business rule, this file tells you which document to open; it does not contain that detail itself.

**Full documentation index:** [`docs/README.md`](docs/README.md)

---

> ## ⚠ RECONSTRUCTION NOTICE — READ BEFORE TRUSTING ANY RULE BELOW
>
> **This `CLAUDE.md` is not the original file.** On 2026-08-25, a separate documentation pass (the Community Management architecture work, described below) wrote a new `CLAUDE.md` to this project's folder without first checking whether one already existed. One did: an earlier, independent QA documentation effort had already produced `knowledge-graph.md` and `modules/login-module.md`, `signup-module.md`, `social-login-module.md`, and `feed-module.md` (all dated 2026-08-24), governed by an original `CLAUDE.md` that this write overwrote. That original file was not staged or backed up first and could not be recovered.
>
> **What you are reading instead** is a reconstruction, assembled on 2026-08-25 from every cross-reference to `CLAUDE.md` found inside the surviving files (`knowledge-graph.md` lines 5, 7, 162, 185, 231). Those references confirm the original defined: a stable entity-ID convention (`module:x`, `screen:x`, `rule:x`, etc.) under a "Documentation Rules" section; a "Knowledge Base Structure" section referencing per-module `modules/*-qa-knowledge.md` QA-checklist files (planned but never created); a "Known Critical Constraints" section listing open conflicts (6 as of 2026-08-24, later referenced again as Feed grew the list); and a dated, newest-first changelog. **Everything else in the sections below that predates 2026-08-25 is inferred from those four data points, not copied from the lost original** — treat it as `NEEDS CONFIRMATION` against the user's memory of the real file, not as `VERIFIED`. Sections and content added on or after 2026-08-25 are new work product from the Community Management pass and the subsequent merge, not reconstruction.
>
> The four surviving files themselves (`knowledge-graph.md`, `login-module.md`, `signup-module.md`, `social-login-module.md`, `feed-module.md`) were **not affected** by the overwrite and are fully intact — only `CLAUDE.md` was lost.

---

## Project Overview

Networked is a multi-tenant community/social-networking platform. A single user account can authenticate via email/password or a third-party social provider, and once authenticated can belong to multiple independent communities, each with its own configuration, membership, branding, and monetization. This knowledge base exists to give any future contributor (human or AI) a reliable architectural map before they document, test, or modify any individual feature — so that no feature is ever analyzed in isolation from the settings, roles, and modules that actually govern it.

**Current status:** Five modules are documented: **Login**, **Sign Up**, **Social Login** (the authentication/entry layer), **Feed** (a community-layer content module, richly detailed across 7 functionalities), and **Community Management** (the anchor of the admin/architecture layer). Community Management itself is documented at two depths: a structural pass across all 27 sub-screens (`community-management.md`), plus four dedicated deep-dive files that go feature-by-feature within specific areas — **Settings**, **Permissions**, **Notifications** (inserted ahead of the fixed order), and **Feature Settings** (also inserted ahead of the fixed order) — each with its own business-rule sequence and companion architecture files. No other module has feature-level test documentation yet. Two documentation tracks — an existing feature-testing effort (Login/Sign Up/Social Login/Feed) and a newer architecture-first effort (Community Management) — were merged into this single knowledge base on 2026-08-25; see the Reconstruction Notice above and the Change Management changelog below for what that merge did.

---

## Product Architecture

Networked is built from three layers that must not be conflated:

- **Authentication Layer** — precedes community membership entirely: Login (email/password), Sign Up (email registration, verification, first login), Social Login (sign-up/sign-in via third-party OAuth provider). See `docs/modules/login-module.md`, `signup-module.md`, `social-login-module.md`.
- **Platform Layer** — spans all communities a user belongs to once authenticated: Explore (discover/create communities), Billing (the platform subscription a community owner pays Networked), Profile, Profile Visits, the aggregated Notifications inbox, Messages, Change Password.
- **Community Layer** — scoped to one selected community/tenant at a time: Feed, Directory, Events, Courses, Career Opportunities, Companies & Services, Fundraising Initiatives, Media Center, Newsletter, Spaces, Offers, and the entire Community Management admin console.

A fourth surface, **Admin Pages** (`/admin-pages/*`), overlaps with Community Management in several categories. Its exact relationship to Community Management is unresolved — see Known Unknowns.

Several entities are referenced by documented modules but have no dedicated documentation yet: `module:media-centre`, `module:community`, `module:space`, `module:discover`, `module:notifications` (the platform inbox, distinct from Community Management's Notifications *settings*), `module:oauth-provider`, `service:ai-content-assist`, `module:follow`, `entity:top-header-navigation`. These are tracked as UNDOCUMENTED entities in the knowledge graph, not omissions from this list.

Full diagrams: [`docs/architecture/knowledge-graph.md`](docs/architecture/knowledge-graph.md) §1 and §10.

---

## Application Layers

| Layer | Governs | Can it block the layer below it? |
|---|---|---|
| Platform Billing (plan tier) | Storage, admin seats, support tier, which Feature bundle is even available | Yes — an expired plan blocks the entire community regardless of its own configuration |
| Community Feature registry | Whether a module exists in this community at all | Yes — a disabled Feature removes the module from nav/composer/permissions entirely |
| Community-wide Settings/Permissions/Notifications/Roles | Default behavior for the whole community | Partially — Spaces may override (unconfirmed mechanism) |
| Per-Space configuration | Space-specific behavior | Unconfirmed scope |
| Per-Role Privileges & Restrictions | Individual user capability and peer visibility | Finest-grained layer |
| Per-user preference | Only confirmed exception: Chat notifications | Cannot be overridden by admin config |

This table describes configuration *within* a community, downstream of the Authentication Layer above — a user must complete Login/Sign Up/Social Login before any of these layers apply to them. Detail: [`docs/architecture/settings-dependency-map.md`](docs/architecture/settings-dependency-map.md).

---

## Major Modules

| Module | Layer | Doc | Depth |
|---|---|---|---|
| Login | Authentication | [`docs/modules/login-module.md`](docs/modules/login-module.md) | 1 functionality (Email/Password Login), full detail |
| Sign Up | Authentication | [`docs/modules/signup-module.md`](docs/modules/signup-module.md) | 1 functionality (Email Sign-Up, Verification & First Login), full detail |
| Social Login | Authentication | [`docs/modules/social-login-module.md`](docs/modules/social-login-module.md) | 1 functionality (Social Sign-Up/Sign-In via third-party provider), full detail |
| Feed | Community | [`docs/modules/feed-module.md`](docs/modules/feed-module.md) | 7 functionalities (Create Post, and 6 others), full detail |
| Community Management | Community (admin console) | [`docs/modules/community-management.md`](docs/modules/community-management.md) | Structural/architectural pass across all 27 sub-screens, **plus 4 dedicated deep dives**: [`-settings.md`](docs/modules/community-management-settings.md), [`-permissions.md`](docs/modules/community-management-permissions.md), [`-notifications.md`](docs/modules/community-management-notifications.md), [`-features.md`](docs/modules/community-management-features.md). Roles remains the next stage in the fixed per-module order (Documentation Rules item 6); Users, Business Rules, and Admin/Moderation stages have not yet been started as dedicated deep dives. |

Every other module named in "Product Architecture" above (Directory, Events, Courses, Career Opportunities, Companies & Services, Fundraising Initiatives, Media Center, Newsletter, Spaces, Offers, Explore, Billing, Profile, Messages) is referenced only — no dedicated file exists. Full inventory including UNDOCUMENTED cross-references: [`docs/architecture/module-dependency-map.md`](docs/architecture/module-dependency-map.md) and [`docs/architecture/knowledge-graph.md`](docs/architecture/knowledge-graph.md) §1.

---

## Core Configuration

Configuration resolves through the layered model in "Application Layers" above. The single most important structural fact: most Community Management screens are explicitly labeled *"Global Setting… applied to all Spaces… Spaces can still be customized."* Treat every community-wide setting as potentially Space-overridable until confirmed otherwise. Full settings-to-module mapping: [`docs/architecture/settings-dependency-map.md`](docs/architecture/settings-dependency-map.md).

---

## Roles & Permissions

Default roles confirmed live in the Community Management console: Owner (fixed super-role), Admin, Moderator, Contributor, Viewer, plus admin-defined custom roles. Every role carries two independent axes: **Privileges** (what it can do, 85 per-feature actions across 32 groups) and **Restrictions** (what it cannot see/do to another specific role, 6 peer-to-peer dimensions). A separate, smaller set of 13 cross-cutting admin capabilities (plus a 14th row, "Advanced Permissions," which is a navigation link rather than a capability of its own — `ADMIN-PERM-14`) lives directly on Community Management → Permissions. **The full matrix and all terminology live in exactly one place:** [`docs/architecture/roles-permissions-map.md`](docs/architecture/roles-permissions-map.md) — do not re-list permissions anywhere else; reference this file. **Deep functional analysis (2026-08-25):** the Permission Model hierarchy, the double-gate relationship between the two permission surfaces, and the Permission↔Restriction precedence question live in [`docs/modules/community-management-permissions.md`](docs/modules/community-management-permissions.md) — see that file before assuming how a permission and a restriction interact.

**Open reconciliation item:** `feed-module.md` uses four role labels — `role:community-admin`, `role:admin-user-role`, `role:community-owner`, `role:post-admin` — written from the user's functionality description before the Roles & Permissions console was explored live, and they are not yet mapped one-to-one onto the five confirmed live roles above (tracked as `conflict:feed-role-terminology` in the knowledge graph). Do not assume `role:post-admin` means "Admin" — treat the mapping as NEEDS CONFIRMATION until checked against the live matrix.

---

## Notification Architecture

Two systems, kept separate: **trigger configuration** (what generates a notification, In-App/Email, per content type) and **delivery infrastructure** (the connected ESP/SMTP that actually sends email). Chat is the one confirmed exception, controlled per-user. Full trigger registry: [`docs/architecture/notification-architecture.md`](docs/architecture/notification-architecture.md).

Feed's functionality docs flag a related open gap — `conflict:feed-notification-channel-gap` — where certain Feed interactions (see `feed-module.md` Notifications section) don't clearly map to an entry in the CM trigger registry. Resolving this is listed as a Known Unknown below rather than guessed at here. **This gap is directly relevant to the 2026-08-25 finding that no Like/Comment/Share notification was observed in live data** — see `docs/modules/community-management-notifications.md` §6–§9.

**Deep functional analysis (2026-08-25):** the full 30-section Notifications module analysis — including a **third layer** beyond the two above, a user-level **Notification Preferences** modal (previously only inferred to exist) that lets each user further narrow what they see — lives in [`docs/modules/community-management-notifications.md`](docs/modules/community-management-notifications.md), with per-event IDs in [`docs/architecture/notification-event-catalog.md`](docs/architecture/notification-event-catalog.md) and a trigger-level dependency table in [`docs/architecture/notification-dependency-map.md`](docs/architecture/notification-dependency-map.md). Do not assume how the community-wide and user-level layers combine — precedence is explicitly unconfirmed (`CM-NOTIF-002`).

---

## Feature Settings

`Community Management → Features` (live URL: `/community-management/feature`, singular) is a **separate control layer from Community Settings, Roles, Permissions, User Restrictions, and Notifications** — it governs whether a module *exists in the community at all*, upstream of every other layer. 32 individually-toggleable features exist across 4 groups (20 Popular, 4 Community, 3 Moderation, 5 Invitation); only Popular Features can be renamed, and renaming is confirmed UI-label/sidebar-scoped only, not a business-entity or URL/route change.

**Deep functional analysis (2026-08-25):** the full 24-section Feature Settings module analysis — including the permanent six-layer distinction (Community Setting → Feature Setting → Role → Permission → Restriction → Notification Setting), the Content-Approval-Feature-vs-Two-Step-Posting double-gate finding, and the first directly-confirmed per-Space override mechanism (a rename-modal checkbox) — lives in [`docs/modules/community-management-features.md`](docs/modules/community-management-features.md), with a per-feature dependency table in [`docs/architecture/feature-dependency-map.md`](docs/architecture/feature-dependency-map.md). Do not assume a feature's disabled-state behavior — no feature has been toggled off live in any pass to date (`CM-FEATURE-007`).

---

## Cross-Module Dependencies

The application is not a set of independent modules — a change in one area routinely affects several others. The full, evidence-tagged table of every discovered module-to-module dependency lives in [`docs/architecture/module-dependency-map.md`](docs/architecture/module-dependency-map.md); the visual index is [`docs/architecture/knowledge-graph.md`](docs/architecture/knowledge-graph.md).

### Cross-Module Impact Analysis (apply this to every future feature)

Before documenting or changing any feature, check it against all twelve of the following. Record a "yes/no/unknown" for each in the feature's documentation:

1. **Configuration Impact** — What settings control it?
2. **Permission Impact** — Which roles and permissions control it?
3. **User Impact** — Which users can access it?
4. **UI Impact** — Which buttons, menus, pages, or components appear/disappear?
5. **Notification Impact** — Does it generate email or in-app notifications?
6. **Admin Impact** — Does an administrator need to approve, manage, or moderate it?
7. **Module Impact** — Which other modules depend on it?
8. **Data Impact** — Does it create/update/delete data used elsewhere?
9. **Workflow Impact** — Does it change another workflow?
10. **Reporting Impact** — Does it affect counts, dashboards, reports, or analytics?
11. **Security Impact** — Does it affect visibility or access restrictions?
12. **Testing Impact** — Which existing test scenarios could be affected?

### Feature Documentation Workflow

When given a new feature to document (e.g., "Create Post"), do **not** jump straight to writing an isolated feature doc. First trace it through the relevant chain — for example:

```
Create Post → Feed → Community Settings → Feature Settings → Roles & Permissions
  → User Role → Post Permissions → Content Approval → Notification Settings
  → Email → In-App Notification → Moderation → Reported Content
```

Then: (a) document the feature itself in the appropriate `docs/modules/*.md` file, using the per-functionality template described in Documentation Rules below; (b) if a dependency already exists in `module-dependency-map.md` / `roles-permissions-map.md` / `notification-architecture.md` / `knowledge-graph.md`, **reference it, do not repeat it**; and (c) if a new dependency is discovered, add it to the relevant architecture document immediately, in the same pass.

---

## Business Rules

Three conventions now coexist by design, not by oversight:

- **Table-based rules** (`BR-001`–`BR-027`) for Community-Management-wide rules not tied to one specific deep-dive file, in [`docs/business-rules/community-management-rules.md`](docs/business-rules/community-management-rules.md). Each row: Rule ID, Business Rule, Source Module, Affected Modules, Condition, Expected Outcome, Status.
- **Entity-based rules** (`rule:login-xxx`, `rule:signup-xxx`, `rule:social-login-xxx`, `rule:feed-xxx`) embedded directly inside each Authentication/Feed module's own "Business Rules" section and cross-indexed in [`docs/architecture/knowledge-graph.md`](docs/architecture/knowledge-graph.md) §4.
- **Per-deep-dive-file rules** (`CM-<AREA>-NNN`, e.g. `CM-SET-001`–`CM-SET-008` in [`docs/modules/community-management-settings.md`](docs/modules/community-management-settings.md) §17, `CM-PERM-001`–`CM-PERM-007` in [`docs/modules/community-management-permissions.md`](docs/modules/community-management-permissions.md) §26, and `CM-NOTIF-001`–`CM-NOTIF-007` in [`docs/modules/community-management-notifications.md`](docs/modules/community-management-notifications.md) §26) — added 2026-08-25 for rules discovered while producing a dedicated deep-dive file for one area of a module (Settings, Permissions, Notifications, and going forward Roles, etc.). Each such deep-dive file owns its own sequence.

**Do not force these into one numbering scheme.** They were built by different, independently-valid processes at different times. New Community-Management-wide rules not tied to a specific deep-dive file get new sequential `BR-xxx` IDs; new rules for the Login/Sign Up/Social Login/Feed modules follow that module's existing `rule:<module>-xxx` slug convention; new rules discovered while writing a new per-area deep-dive file get that file's own `CM-<AREA>-NNN` sequence. All three are permanent identifiers — never renumber or delete an existing one in any scheme.

---

## Documentation Rules

1. **This file stays concise.** If you're adding more than a pointer + one or two sentences to `CLAUDE.md`, the content probably belongs in a `docs/` file instead.
2. **No duplication.** Every matrix, table, or detailed rule lives in exactly one file. Every other document links to it. See `docs/README.md` "Rules for Extending This Structure" for the specific ownership map (permissions → `roles-permissions-map.md`, settings → `settings-dependency-map.md`, notifications → `notification-architecture.md`, business rules → `business-rules/*.md` and each module's own Business Rules section).
3. **One module = one file** under `docs/modules/`. **The required template going forward is the richer, per-functionality structure used by `feed-module.md`** (chosen 2026-08-25 as more mature than the structural-pass style used for `community-management.md`): Module Overview → Purpose → Users/Roles → Entry Points → Main Screens → Features → one deep-dive subsection per Functionality → then module-level Business Rules, Validations, Permissions, Workflows, APIs, Database/Data, Notifications, Integrations, Dependencies, Cross-Module Impact, QA Considerations, Automation Considerations, Known Issues, Unknown Information, Needs Confirmation, Changelog. `community-management.md` is grandfathered as-is (it documents 27 screens structurally, not feature-by-feature) — it does not need retrofitting, but any *new* module file, and any future feature-level deep-dive added to `community-management.md` itself, should follow this template.
4. **Every claim is tagged** — see Known Unknowns below for the classification system. An untagged claim should be treated as incomplete documentation.
5. **Stable entity IDs.** Every entity referenced in the knowledge graph or cross-linked across documents carries a permanent, lowercase, colon-prefixed ID that is never reused or reassigned once a document exists at that ID:

   | Prefix | Used for | Example |
   |---|---|---|
   | `module:` | A top-level application module | `module:feed`, `module:community-management` |
   | `screen:` | A specific page/screen within a module | `screen:login-page` |
   | `role:` | A named user role or role label | `role:community-owner` |
   | `rule:` | A business rule embedded in a module doc | `rule:feed-post-visibility` |
   | `conflict:` | An open ambiguity or contradiction | `conflict:feed-role-terminology` |
   | `service:` | An external or internal service dependency | `service:ai-content-assist` |
   | `entity:` | Anything else worth naming that doesn't fit the above | `entity:top-header-navigation` |
   | `qa:` | A QA-knowledge/test-checklist record (planned, not yet used — see below) | *(none created yet)* |

6. **Fixed per-module analysis order (permanent rule, added 2026-08-25).** Every module from this point forward is analyzed and documented in this order, not treated as one flat write-up: **Module → Settings → Permissions → Roles → Users → Features → Business Rules → Notifications → Admin/Moderation → Cross-Module Dependencies → Knowledge Graph → QA Impact.** Each stage may be split into its own deep-dive file under `docs/modules/<module>-<stage>.md` (e.g., [`community-management-settings.md`](docs/modules/community-management-settings.md) for the Settings stage, [`community-management-permissions.md`](docs/modules/community-management-permissions.md) for the Permissions stage) when the stage is substantial enough to warrant one, with the module's main file (`docs/modules/community-management.md`) linking to it rather than duplicating it — the same no-duplication rule as everywhere else in this knowledge base. **Permissions, Notifications (inserted ahead of order), and Feature Settings (inserted ahead of order) are now complete (2026-08-25). Community Management → Roles is the next confirmed stage in the fixed order; do not skip ahead to Users before it.**
7. **Planned: per-module QA-knowledge files.** The reconstructed references in `knowledge-graph.md` indicate the original knowledge base planned a `docs/modules/<module>-qa-knowledge.md` file per module, separate from the module's functional documentation, to hold QA-specific checklists/test-consideration detail addressed by `qa:x` entities. **None exist yet for any module** (confirmed empty as of 2026-08-25). Per the user's standing instruction, do not create these yet — they belong to the future feature/test-documentation phase, not the current architecture phase.
8. **Pre-documentation dependency-chain requirement (permanent rule, added 2026-08-25 during the Permissions pass).** Before documenting any feature the user provides, first determine its full chain: **Feature → Module → Feature Setting → Role → Permission → Restriction → User Access → UI Visibility → Action → Business Rule → Notification → Admin/Moderation → Cross-Module Impact.** This dependency analysis must happen *before* writing the feature's documentation, not after — it determines which existing architecture documents the new feature doc must link to (rather than duplicate) and which ones need a new row added in the same pass. This generalizes the Permission Model hierarchy established in [`docs/modules/community-management-permissions.md`](docs/modules/community-management-permissions.md) §2 to every future module, not only Permissions-related ones.
9. **Pre-documentation notification-chain requirement (permanent rule, added 2026-08-25 during the Notifications pass, extends rule 8 above).** Whenever a new feature is documented, additionally check it against this chain before writing: **Feature → Event → Notification Rule → Recipient → Community Setting → Feature Setting → Role → Permission → User Preference → Channel → UI/Notification Center → Email/Digest → Related Modules.** The `User Preference` link is new as of this rule — it did not appear in rule 8's chain and reflects the 2026-08-25 discovery that a user-level Notification Preferences layer exists independent of community-admin configuration (see [`docs/modules/community-management-notifications.md`](docs/modules/community-management-notifications.md) §12). As with rule 8, this must happen *before* writing the feature's documentation, and determines which architecture documents (notably `docs/architecture/notification-event-catalog.md` and `docs/architecture/notification-dependency-map.md`, in addition to the documents rule 8 already names) need a new row added in the same pass.
10. **Pre-documentation twelve-layer chain requirement (permanent rule, added 2026-08-25 during the Feature Settings pass — supersedes neither rule 8 nor rule 9 as the applicable pass-specific chain, but is the most complete version to date and is the one to apply going forward).** Whenever a new feature is documented, check it against this chain before writing: **Community Setting → Feature Setting → Role → Permission → Restriction → User Access → Feature Action → Business Rule → Notification → Admin/Moderation → Cross-Module Impact.** This chain formalizes, for the first time as a single named rule, the six-layer distinction discovered while producing [`docs/modules/community-management-features.md`](docs/modules/community-management-features.md) — Community Setting (community-level behavior) is structurally distinct from Feature Setting (feature/module availability), which is distinct from Role (access-group identity), Permission (what a Role can do), Restriction (peer-to-peer access limit), and Notification Setting (whether/how a notification generates/delivers). It also determines which architecture documents (notably `docs/architecture/feature-dependency-map.md`, in addition to the documents rules 8 and 9 already name) need a new row added in the same pass.

---

## Knowledge Graph Rules

The graph lives in [`docs/architecture/knowledge-graph.md`](docs/architecture/knowledge-graph.md) and now contains two complementary notations, kept side by side rather than forced into one:

- **Entity-relationship tables** (`ENTITY → relationship phrase → ENTITY`, free-text relationship phrases, one row per fact) — the original convention, covering Login/Sign Up/Social Login/Feed (§1–§9). Continue this convention for any new fact in that track.
- **Mermaid diagrams with a fixed relationship vocabulary** — the convention introduced for the Community Management track (§10): `MODULE → contains → FEATURE`, `SETTING → controls → MODULE`, `ROLE → has → PERMISSION`, `PERMISSION → controls → FEATURE`, `FEATURE → depends on → SETTING`, `FEATURE → triggers → NOTIFICATION`, `FEATURE → affects → USER`, `FEATURE → moderated by → ADMIN`, `FEATURE → related to → MODULE` (or `OTHER FEATURE`). Do not invent new relationship verbs in this vocabulary without adding them here first.

Rules that apply to both: every entity carries a stable ID per the Documentation Rules table above. A new diagram or table row is added only for a relationship that is `VERIFIED`/`CONFIRMED`/`OBSERVED` (or explicitly marked otherwise on the entry itself) — never diagram a guess as if it were settled. The knowledge graph is a **visual/relational index**, not a duplicate data store — it links to the architecture documents and module docs for full detail rather than repeating their tables.

---

## Source of Truth Rules

The business input explicitly provided by the product owner is the **primary requirement source**. Direct application observation (QA environment, or facts already recorded in a module's own testing) is used to verify, extend, and cross-check that input — not to override it.

**If application behavior conflicts with a stated business requirement, do not silently change the documented requirement.** Instead, report it in this exact format:

```
CONFLICT DETECTED
Documented Requirement: <what was stated>
Observed Application Behavior: <what was seen in the app>
Difference: <the specific mismatch>
Possible Impact: <what this could affect>
Question for Confirmation: <what needs to be resolved, and by whom>
```

Log the conflict in the relevant document's "Open Items"/"Needs Confirmation" section (or as a new `conflict:x` entity in the knowledge graph) rather than editing the original requirement away, until the product owner resolves it.

---

## Known Unknowns

### Classification System (standard going forward, all documents)

As of 2026-08-25, the following five tags are the **standard classification system for this entire knowledge base**, superseding the CONFIRMED/OBSERVED/INFERRED/UNKNOWN/TO BE CONFIRMED scheme used while the Community Management track was documented in isolation:

| Tag | Meaning |
|---|---|
| **VERIFIED** | Confirmed by direct observation/testing in the application |
| **USER_PROVIDED** | Stated directly by the user/product owner |
| **INFERRED** | A reasonable interpretation drawn from VERIFIED/USER_PROVIDED facts, but not itself explicitly stated or seen |
| **UNKNOWN** | Not yet investigated at all |
| **NEEDS CONFIRMATION** | A specific open question that needs Product/Business sign-off before it can be treated as settled |

**Terminology bridge to existing documents** (nothing already written has been retagged — this table exists so the two vocabularies can be read interchangeably): `USER_PROVIDED ≈ CONFIRMED` · `VERIFIED ≈ OBSERVED` · `NEEDS CONFIRMATION ≈ TO BE CONFIRMED` · `INFERRED = INFERRED` · `UNKNOWN = UNKNOWN`. The five `docs/architecture/*.md` files and `docs/modules/community-management.md` keep their original CONFIRMED/OBSERVED/INFERRED/UNKNOWN/TO BE CONFIRMED tags as-written; only *new* material added anywhere from 2026-08-25 onward uses VERIFIED/USER_PROVIDED/INFERRED/UNKNOWN/NEEDS CONFIRMATION.

**Rule:** never silently promote an INFERRED item to VERIFIED/CONFIRMED. Promotion requires either a new explicit business statement or a new direct observation, and should update the tag where the claim lives, not just where it's referenced.

### Current Top-Level Unknowns (Community Management track — see individual documents' "Open Items" sections for the full register)

- Exact mapping of platform Billing plan tier → which specific Features unlock.
- Whether Spaces have their own dedicated Settings/Permissions/Notifications/Roles screens mirroring the community-wide ones — **PARTIALLY ADDRESSED 2026-08-25 (Features pass):** the per-Space override mechanism was first concretely located, but only for Feature renaming specifically — an inline checkbox in the rename modal ("The changes will apply to all spaces"), not a separate per-Space configuration screen (`CM-FEATURE-003`). Whether this same inline-checkbox pattern generalizes to the other three "Global Setting" screens (Settings, Permissions, Notifications), or whether feature renaming is a special case with its own unique mechanism, remains NEEDS CONFIRMATION. See `docs/modules/community-management-features.md` §14.
- The precise relationship between `/community-management/*` and `/admin-pages/*`.
- ~~Contents of "Advanced Permissions"~~ — **RESOLVED 2026-08-25:** confirmed to be a navigation link to the Roles & Permissions role list, not a separate permission set. See `docs/modules/community-management-permissions.md` §1.
- ~~Exact location of the user-specific notification setting surface~~ — **RESOLVED 2026-08-25:** it is the Notification Preferences modal, reached from the account/profile menu. See `docs/modules/community-management-notifications.md` §12.
- **New 2026-08-25 (Notifications pass):** precedence between the community-wide Notifications screen and the user-level Notification Preferences relevance filter — see `docs/modules/community-management-notifications.md` §12, CM-NOTIF-002.
- **New 2026-08-25 (Notifications pass):** whether Like, Comment, or Share generate any notification at all — no evidence found either way in live data. See `docs/architecture/notification-event-catalog.md` NOTIF-FEED-002/003/004.
- Exact recipient-targeting logic for admin-directed notifications (join requests, reports, pending approvals, referrals, feedback).
- Full standalone behavior of Directory, Events, Polls & Surveys, Ask & Offer Help, and Huddle/Webinar (seen only via navigation/permission references so far).
- **New 2026-08-25 (Permissions pass):** Permission-vs-Restriction precedence (does a Restriction override an otherwise-granted Permission for its specific target role) — the single highest-impact open question from the Permissions deep dive, touching Messaging, Directory, and Profile. See `docs/modules/community-management-permissions.md` §13/§18/§27.
- **New 2026-08-25 (Permissions pass):** whether the two permission surfaces (Community-Administration `ADMIN-PERM-NN` vs. Privileges-matrix `PERM-<GROUP>-NN`) that both gate Feed/Spaces/Media Center/Content Moderation resolve conflicts by one taking precedence, or are truly independent gates that must both be satisfied.
- **New 2026-08-25 (Permissions pass):** the Hidden-UI vs. Visible-but-disabled vs. Visible-but-access-denied distinction has only been confirmed at the Feature level (BR-001), not at the individual-permission level, and not from an actual non-Admin logged-in session — recommended as the next verification pass.
- **New 2026-08-25 (Features pass) — the single most-repeated open item across every pass to date:** no Feature has ever been toggled off/disabled live in this or any prior pass (Settings, Permissions, Notifications, Features), across the entire multi-pass project. The complete disabled-state behavior model — existing-data handling, direct URL/bookmark/shared-link access, permission persistence on re-enable, notification-trigger visibility, and navigation removal — remains unconfirmed for all 32 Feature-registry entries. A dedicated controlled test in an isolated test community (not the shared QA community used throughout) is the standing top recommendation. See `docs/modules/community-management-features.md` §9–§11/§29–30 and `docs/architecture/feature-dependency-map.md`.

### Known Critical Constraints (carried forward from the reconstructed original — Login/Sign Up/Social Login/Feed track)

These are long-standing open ambiguities/contradictions first logged in `knowledge-graph.md` §6 (14 entries as of the 2026-08-25 merge, referenced there as `conflict:x`) and echoed here per the reconstructed convention that `CLAUDE.md` surface a "Known Critical Constraints" summary rather than only burying them in the graph file. Full detail, evidence, and dates for each: [`docs/architecture/knowledge-graph.md`](docs/architecture/knowledge-graph.md) §6.

- `conflict:destination-ambiguity`, `conflict:duplicate-community-creation`, `conflict:verification-gate-one-sided`, `conflict:email-uniqueness-scope`, `conflict:no-api-docs`, `conflict:no-permission-model` — open ambiguities from the Login/Sign Up/Social Login track.
- `conflict:login-url-mismatch`, `conflict:community-vs-community-management` — cross-track naming/routing ambiguities (the latter partially addressed by the 2026-08-25 merge; see the graph file's dated update).
- `conflict:feed-visibility-precedence`, `conflict:feed-header-permission-gap`, `conflict:feed-header-scope-ambiguity`, `conflict:feed-role-terminology`, `conflict:feed-edit-delete-asymmetry`, `conflict:feed-share-link-bypasses-visibility`, `conflict:feed-collaborate-vs-sharing`, `conflict:feed-notification-channel-gap`, `conflict:feed-kudos-filter-missing`, `conflict:feed-following-undocumented` — open ambiguities from the Feed track.

Do not resolve any of these by assumption. Each needs either a new user statement or a new direct observation, per the Source of Truth Rules above.

---

## Change Management

- New information that **adds** to an existing document: append it, tag it, and update the relevant "Open Items"/"Needs Confirmation" section if it resolves an open question.
- New information that **contradicts** an existing VERIFIED/USER_PROVIDED (or legacy CONFIRMED/OBSERVED) entry: follow the Source of Truth conflict-reporting format above — do not overwrite silently.
- Every document that changes as a result of documenting a new feature must be updated **in the same pass** (the feature's own module doc, plus `module-dependency-map.md`, `roles-permissions-map.md`, `notification-architecture.md`, `business-rules/*.md` or the module's own Business Rules section, and `knowledge-graph.md` wherever the new feature touches them).
- **Changelog convention** (reconstructed from the pattern already used in `knowledge-graph.md` and every `modules/*.md` file): newest entry first, one dated bullet per change, stating exactly what was added/changed and explicitly noting when nothing was assumed beyond the cited source. This file's own changelog:

  - **2026-08-25 (6)** — Consistency/completeness review pass across the full knowledge base (no new live QA, no new deep-dive file) — read every file under `docs/` and this file end to end and reconciled `CLAUDE.md` and `knowledge-graph.md` against what the four Community Management deep-dive files (Settings/Permissions/Notifications/Features) actually contain. Found and fixed several places where the two "index" files had gone stale relative to the underlying module docs: the "Current status" summary and the "Major Modules" table still described Community Management as documented "structurally rather than feature-by-feature," with no mention of the four deep-dive files that now exist; the admin-capabilities count under "Roles & Permissions" said "14 cross-cutting admin capabilities" when one of those 14 rows (`ADMIN-PERM-14`, "Advanced Permissions") is a navigation link, not a capability, per `community-management-permissions.md` §1; and `knowledge-graph.md`'s own "Last updated" line was still stamped 2026-08-24 despite four full deep-dive sections (§11–§14) having been merged in on 2026-08-25. Also surfaced two knowledge items that existed in the deep-dive files but had never been elevated to this file's top-level summaries: the per-Space override checkbox found for feature renaming (`CM-FEATURE-003`) is a genuine, if partial, answer to the long-open "where do Spaces override community-wide settings" question and is now cross-referenced under Known Unknowns; and the fact that no Feature has ever been disabled live in any pass to date — the single most-repeated gap across the Settings/Permissions/Notifications/Features passes — is now called out as its own top-level Known Unknown rather than left implicit inside the Features file alone. Added a new knowledge-graph diagram (§14.4) visualizing the per-Space override finding against the still-open general "Global Setting" question. No facts were changed, retagged, or promoted from INFERRED to VERIFIED — every edit either corrected a now-stale summary to match already-VERIFIED underlying content, or added a cross-reference/pointer to content that already existed. Link-checker re-run after all edits: zero broken links.
  - **2026-08-25 (5)** — Completed a Community Management → Feature Settings deep dive, inserted ahead of the fixed per-module order at explicit user request (Roles remains the next stage in that order once resumed): [`docs/modules/community-management-features.md`](docs/modules/community-management-features.md), a full 24-section analysis, plus one new companion file, [`docs/architecture/feature-dependency-map.md`](docs/architecture/feature-dependency-map.md) (a per-feature Controlled-By/Depends-On/Permissions/Roles/Restrictions/Notifications/Related-Modules table). Established the exact 32-feature inventory across 4 groups (20 Popular, 4 Community, 3 Moderation, 5 Invitation), all observed enabled with no disabled feature available for passive observation this pass; captured the exact rename-modal text confirming renaming is UI-label/sidebar-scoped only, plus the first directly-confirmed instance anywhere in this knowledge base of the long-referenced per-Space override mechanism (a checkbox, not a separate screen); and produced the clearest confirmed real-world example yet of a Feature Setting and a Permissions-screen enforcement toggle operating as independent, non-conflicting layers (Content Approval Feature = On, Enable Two Step Posting = Off, simultaneously). Also found that 7 enabled features (Analytics, Polls and Surveys, Member Following, Website Builder, Ask and Offer Help, Huddle, Monetization) are absent from both the top nav bar and the "More" dropdown, disproving any assumed 1:1 relationship between enabled state and nav visibility, and that three features (Automated Content Moderation, Branded Emails, Monetization) have no corresponding Privileges-matrix group at all. Added business rules `CM-FEATURE-001`–`007` and permanent Documentation Rule 10 (the twelve-layer Community Setting→Feature Setting→Role→Permission→Restriction→User Access→Feature Action→Business Rule→Notification→Admin/Moderation→Cross-Module Impact pre-documentation chain, the most complete version to date, superseding neither rule 8 nor rule 9 but the one to apply going forward). Updated `module-dependency-map.md`, `settings-dependency-map.md`, `roles-permissions-map.md`, `notification-architecture.md`, `knowledge-graph.md` §14, `community-management-rules.md`, and `docs/README.md` accordingly. The single largest open item carried into the next pass: no feature has ever been toggled off live in this or any prior pass, so the entire disabled-state behavior model (existing data, direct URL access, permission persistence, notification-trigger visibility) remains TO BE CONFIRMED for all 32 features, with a dedicated controlled test in an isolated test community recommended as the top next step. Per the standing instruction, individual Feed functionality (the detailed Create Post feature itself) was **not** documented this pass — only the dependency architecture around it.
  - **2026-08-25 (4)** — Completed a Community Management → Notifications deep dive, inserted ahead of the fixed per-module order at explicit user request (Roles remains the next stage in that order once resumed): [`docs/modules/community-management-notifications.md`](docs/modules/community-management-notifications.md), a full 30-section analysis, plus two new companion files, [`docs/architecture/notification-event-catalog.md`](docs/architecture/notification-event-catalog.md) (per-event `NOTIF-<MODULE>-NNN` IDs) and [`docs/architecture/notification-dependency-map.md`](docs/architecture/notification-dependency-map.md) (trigger-level dependency table). Live QA located and fully captured the previously-unconfirmed user-level Notification Preferences modal (a 3-tier relevance filter mirrored across In-App/Email, plus extensive Chat/Messaging controls whose UI text references "Mattermost Desktop Apps" — an INFERRED architectural clue, not independently corroborated); corrected the Email Digest frequency set from a partial 3-option listing to the full 6 options; and captured real in-app notification-center data confirming several event types (profile visits, community invitations, join requests, invitation acceptances) while also producing a significant negative finding — no Like, Comment, or Share notification was observed despite live Feed activity existing. Added business rules `CM-NOTIF-001`–`CM-NOTIF-007` and permanent Documentation Rule 9 (the Feature→Event→NotificationRule→...→Related Modules pre-documentation checklist, extending rule 8). Updated `notification-architecture.md`, `module-dependency-map.md`, `settings-dependency-map.md`, `roles-permissions-map.md`, `knowledge-graph.md` §13, `community-management-rules.md`, and `docs/README.md` accordingly. The single largest open item carried into the next pass: whether a role's lack of a module's View/Interact permission suppresses that module's notification — unresolved for every module checked. Per the standing instruction, individual Feed features (Create Post, Like, Comment, Share as user-facing functionality deep-dives) were **not** started this pass.
  - **2026-08-25 (3)** — Completed the Permissions stage of the fixed per-module analysis order: [`docs/modules/community-management-permissions.md`](docs/modules/community-management-permissions.md) (Community Management → Permissions), a full 30-section deep dive. Added stable Permission IDs (`ADMIN-PERM-NN`, `PERM-<GROUP>-NN`, `REST-NN`) to all 105 rows of `roles-permissions-map.md` §2–§4; resolved the long-open "Advanced Permissions" unknown (it is a navigation link, not a separate permission set); documented the generalized Permission Model hierarchy (Community Setting → Feature → Role → Permission → Restriction → User Access → UI Visibility → Action → Result), the double-gate pattern between the Community-Administration and Privileges-matrix surfaces, and a checkbox-independence finding between Content Approval and Feed Post; added business rules `CM-PERM-001`–`CM-PERM-007`; added the permanent pre-documentation dependency-chain rule (Documentation Rules item 8); and updated `knowledge-graph.md` §12, `module-dependency-map.md`, `community-management-rules.md`, and `docs/README.md` accordingly. The single largest identified gap: all live checkbox ground-truth was captured from the admin configuration screen, not from an actual non-Admin logged-in session — the Hidden/Disabled/Denied UI-impact question remains unverified from a real restricted session. Per the standing instruction, Notifications was **not** started as a dedicated module stage this pass. Roles is next, per the fixed order — no work started on Users or Features.
  - **2026-08-25 (2)** — Added the permanent fixed per-module analysis order (Module → Settings → Permissions → Roles → Users → Features → Business Rules → Notifications → Admin/Moderation → Cross-Module Dependencies → Knowledge Graph → QA Impact) and the `CM-<AREA>-NNN` per-deep-dive-file business-rule convention, triggered by the first such deep dive: [`docs/modules/community-management-settings.md`](docs/modules/community-management-settings.md) (Community Management → Settings). That pass resolved one prior TO BE CONFIRMED item (notification recipient scope has 3 options, not 1), refined BR-007 and BR-011 with concretely-verified detail (an exact Identity Verification fee mechanism; a CONFLICT DETECTED showing Membership Plan joins bypass the general Join Process setting) without deleting or silently overwriting either rule, and updated `settings-dependency-map.md`, `module-dependency-map.md`, `knowledge-graph.md` §11, and `community-management-rules.md` accordingly. Permissions is next, per the new fixed order — no work started on Roles, Users, or Features.
  - **2026-08-25 (1)** — Rebuilt `CLAUDE.md` from scratch as a reconstruction (see Reconstruction Notice above) after the original was overwritten by an earlier pass in this same session that wrote a Community Management architecture doc set without first checking for existing project files. Folded in the Login/Sign Up/Social Login/Feed track (moved to `docs/modules/` unchanged, only same-folder links corrected) and the Community Management track (already restructured into `docs/` per the user's Turn-2 instructions) into one document set and one master index. Declared VERIFIED/USER_PROVIDED/INFERRED/UNKNOWN/NEEDS CONFIRMATION the standard classification going forward, added the terminology bridge, declared the Feed per-functionality template the standard for future modules, and carried forward the 14-item Known Critical Constraints list. No feature-level documentation was started, per standing instruction — this pass is architecture/reconciliation only.

---

## Documentation Index

Full index, folder tree, and navigation guide: [`docs/README.md`](docs/README.md).

Quick map:

```
CLAUDE.md                                    ← you are here (reconstruction, 2026-08-25 — see notice above)
docs/
├── README.md                                ← full index & extension rules
├── architecture/
│   ├── module-dependency-map.md             ← module ↔ module dependencies (Community Management track)
│   ├── settings-dependency-map.md           ← setting → module mapping (Community Management track)
│   ├── roles-permissions-map.md             ← full roles/permissions/restrictions matrix (Community Management track)
│   ├── notification-architecture.md         ← two-systems overview + trigger registry (Community Management track)
│   ├── notification-event-catalog.md        ← per-event NOTIF-<MODULE>-NNN IDs (added 2026-08-25)
│   ├── notification-dependency-map.md       ← trigger-level notification dependency table (added 2026-08-25)
│   ├── feature-dependency-map.md            ← per-feature dependency table (added 2026-08-25)
│   └── knowledge-graph.md                   ← merged entity graph (Login/Sign Up/Social Login/Feed) + Mermaid diagrams (Community Management)
├── modules/
│   ├── login-module.md                      ← Email/Password Login (relocated from project root 2026-08-25)
│   ├── signup-module.md                     ← Email Sign-Up, Verification & First Login (relocated 2026-08-25)
│   ├── social-login-module.md               ← Social Login Sign-Up/Sign-In (relocated 2026-08-25)
│   ├── feed-module.md                       ← Feed, 7 functionalities (relocated 2026-08-25)
│   ├── community-management.md              ← structural pass across all 27 CM sub-screens
│   ├── community-management-settings.md     ← CM → Settings deep dive (added 2026-08-25, first fixed-order stage)
│   ├── community-management-permissions.md  ← CM → Permissions deep dive (added 2026-08-25, second fixed-order stage)
│   ├── community-management-notifications.md ← CM → Notifications deep dive (added 2026-08-25, inserted ahead of the fixed order)
│   └── community-management-features.md     ← CM → Feature Settings deep dive (added 2026-08-25, inserted ahead of the fixed order)
└── business-rules/
    └── community-management-rules.md        ← extracted, evidence-tagged business rules (BR-001–BR-027)
```
