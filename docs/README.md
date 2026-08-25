# Documentation Index

This `docs/` tree is the detailed knowledge base behind the master [`../CLAUDE.md`](../CLAUDE.md). `CLAUDE.md` is the entry point and stays concise; everything with real detail — module behavior, dependency tables, permission matrices, business rules — lives here.

> **2026-08-25 merge note:** this tree now unifies two previously-separate documentation tracks. See [`../CLAUDE.md`](../CLAUDE.md)'s Reconstruction Notice and Change Management changelog for the full story of what was merged and why `CLAUDE.md` itself is a reconstruction.

```
CLAUDE.md                                    ← master entry point (project root, reconstruction — see its own notice)
docs/
├── README.md                                ← this file — documentation structure & index
│
├── architecture/
│   ├── module-dependency-map.md             ← module ↔ module dependency table (Community Management track)
│   ├── settings-dependency-map.md           ← which settings affect which modules (Community Management track)
│   ├── roles-permissions-map.md             ← full roles/permissions/restrictions matrix (source of truth for permission terms)
│   ├── notification-architecture.md         ← two-systems overview + trigger registry (Community Management track)
│   ├── notification-event-catalog.md        ← per-event NOTIF-<MODULE>-NNN ID catalog (added 2026-08-25)
│   ├── notification-dependency-map.md       ← trigger-level notification dependency table (added 2026-08-25)
│   ├── feature-dependency-map.md            ← Feature → Controlled By → Depends On → Permissions/Roles/Restrictions/Notifications table (added 2026-08-25)
│   └── knowledge-graph.md                   ← merged: entity-relationship graph (Login/Sign Up/Social Login/Feed) + Mermaid diagrams (Community Management)
│
├── modules/
│   ├── login-module.md                      ← Email/Password Login — relocated 2026-08-25, content unchanged
│   ├── signup-module.md                     ← Email Sign-Up, Verification & First Login — relocated 2026-08-25, content unchanged
│   ├── social-login-module.md               ← Social Login Sign-Up/Sign-In via third-party provider — relocated 2026-08-25, content unchanged
│   ├── feed-module.md                       ← Feed — 7 functionalities, full per-functionality detail — relocated 2026-08-25, content unchanged
│   ├── community-management.md              ← Community Management — 27 sub-screens, structural pass (not yet feature-by-feature)
│   ├── community-management-settings.md     ← Community Management → Settings deep dive (added 2026-08-25 — first stage of the fixed per-module analysis order in ../CLAUDE.md)
│   ├── community-management-permissions.md  ← Community Management → Permissions deep dive (added 2026-08-25 — second stage of the fixed per-module analysis order)
│   ├── community-management-notifications.md ← Community Management → Notifications deep dive (added 2026-08-25 — inserted ahead of the fixed order per explicit user request)
│   └── community-management-features.md     ← Community Management → Feature Settings deep dive (added 2026-08-25 — inserted ahead of the fixed order per explicit user request)
│       (future: a Roles deep dive resumes the fixed order, then directory.md, events.md, courses.md, offers.md, ... one file per remaining module, using the feed-module.md template — see Rules for Extending This Structure below)
│
└── business-rules/
    └── community-management-rules.md        ← extracted Community Management rules, Rule-ID table (BR-001–BR-027)
        (Login/Sign Up/Social Login/Feed business rules live inside each module's own "Business Rules" section instead — see "Two Business-Rule Conventions" below)
```

## How to Navigate

- **Starting fresh on this project?** Read `../CLAUDE.md` first — including its Reconstruction Notice at the top. It explains the three-layer architecture, points you to every document below, and defines the evidence-classification system (VERIFIED/USER_PROVIDED/INFERRED/UNKNOWN/NEEDS CONFIRMATION) used going forward, with a bridge to the CONFIRMED/OBSERVED/INFERRED/UNKNOWN/TO BE CONFIRMED tags already used in the Community Management documents.
- **Need to know how a user logs in, signs up, or uses social login?** Go to `modules/login-module.md`, `signup-module.md`, or `social-login-module.md`.
- **Need Feed functionality detail (Create Post, Comments, Kudos, Search/Filter, etc.)?** Go to `modules/feed-module.md` — this is also the reference template for how any future module doc should be structured.
- **Need to know what a specific Community Management screen does?** Go to `modules/community-management.md`. For the Settings screen specifically, go to `modules/community-management-settings.md` for the full deep-dive (options, cross-module reach, a CONFLICT DETECTED finding). For Permissions specifically, go to `modules/community-management-permissions.md` for the full deep-dive (Permission Model hierarchy, all 32 Privileges groups, Two-Step Posting/Content Approval, Permission→Notification/UI-Impact analysis, `CM-PERM-001`–`007`). For Notifications specifically, go to `modules/community-management-notifications.md` for the full deep-dive (all settings, the user-level Notification Preferences modal, live in-app evidence, `CM-NOTIF-001`–`007`), plus `architecture/notification-event-catalog.md` for per-event IDs and `architecture/notification-dependency-map.md` for the trigger-level dependency table. For Feature Settings specifically, go to `modules/community-management-features.md` for the full deep-dive (the exact 32-feature inventory, the six-layer Community Setting/Feature Setting/Role/Permission/Restriction/Notification-Setting distinction, the rename mechanism and per-Space-override discovery, `CM-FEATURE-001`–`007`), plus `architecture/feature-dependency-map.md` for the per-feature dependency table.
- **Need to know what depends on what?** Go to `architecture/module-dependency-map.md` (module-to-module) or `architecture/settings-dependency-map.md` (setting-to-module).
- **Need exact permission/restriction terminology?** Go to `architecture/roles-permissions-map.md` — this is the *only* place the full Community Management matrix is written out; every other document links here instead of repeating it.
- **Need notification trigger detail?** Go to `architecture/notification-architecture.md`.
- **Need a visual overview, an entity-relationship fact, or are tracing a cross-module chain?** Go to `architecture/knowledge-graph.md` — it now holds both the original entity-graph tables (Login/Sign Up/Social Login/Feed) and the newer Mermaid diagrams (Community Management), explained in its own MERGE NOTE header.
- **Need to know why a rule exists or its confirmation status?** For Community Management, go to `business-rules/community-management-rules.md`. For Login/Sign Up/Social Login/Feed, go to that module's own "Business Rules" section.
- **Need the list of open conflicts/ambiguities?** Go to `../CLAUDE.md` §Known Unknowns → "Known Critical Constraints," or the fuller detail in `architecture/knowledge-graph.md` §6.

## Two Business-Rule Conventions (kept intentionally separate)

- `business-rules/community-management-rules.md` uses sequential `BR-xxx` IDs in a dedicated table.
- `login-module.md`, `signup-module.md`, `social-login-module.md`, and `feed-module.md` each embed their own `rule:<module>-xxx` entries directly in their "Business Rules" section, cross-indexed in `architecture/knowledge-graph.md` §4.

Do not merge these into one scheme — see `../CLAUDE.md` §Business Rules for why.

## Rules for Extending This Structure

1. **One module = one file** under `modules/`. **New module files must follow the `feed-module.md` template** (Module Overview → Purpose → Users/Roles → Entry Points → Main Screens → Features → one deep-dive subsection per Functionality → module-level Business Rules/Validations/Permissions/Workflows/APIs/Database/Notifications/Integrations/Dependencies/Cross-Module Impact/QA Considerations/Automation Considerations/Known Issues/Unknown Information/Needs Confirmation/Changelog) — this was chosen 2026-08-25 as the standard going forward. `community-management.md`'s structural-pass style is grandfathered for that file only.
2. **Never duplicate a matrix.** Permission/restriction detail lives only in `roles-permissions-map.md`; settings detail lives only in `settings-dependency-map.md`; notification triggers live only in `notification-architecture.md`. A module doc or business-rules doc should link to these, not copy them.
3. **Every new cross-module dependency discovered while documenting a feature must be added to `architecture/module-dependency-map.md`** (and, if it's a visualizable pattern, to `architecture/knowledge-graph.md`). Do this at the time it's discovered, not later.
4. **Every new business rule must get a new sequential ID** in the relevant existing scheme: a new `BR-xxx` for Community-Management-wide rules not tied to a specific deep-dive file, a new `rule:<module>-xxx` for the Login/Sign Up/Social Login/Feed modules, or a new `CM-<AREA>-NNN` (that deep-dive file's own sequence) when writing a dedicated per-area deep-dive file — see `../CLAUDE.md` §Business Rules.
5. **Update this index** whenever a new file is added anywhere under `docs/` — add it to the tree above and to the relevant bullet in "How to Navigate."
6. **Tag everything, using the standard scheme.** New material anywhere in this tree uses VERIFIED/USER_PROVIDED/INFERRED/UNKNOWN/NEEDS CONFIRMATION (defined in `../CLAUDE.md` §Known Unknowns, with the terminology bridge to the legacy CONFIRMED/OBSERVED/INFERRED/UNKNOWN/TO BE CONFIRMED tags already present in the Community Management documents — those are not being retagged). Do not write an untagged claim into any document in this tree.
7. **Conflicts get logged, not silently resolved.** If new information contradicts an existing VERIFIED/USER_PROVIDED (or legacy CONFIRMED/OBSERVED) entry anywhere in this tree, follow the `CLAUDE.md` §Source of Truth Rules conflict-reporting format instead of editing the old entry away — log it as a new `conflict:x` entity if it's graph-worthy.
8. **New entities get stable IDs** per the `module:`/`screen:`/`role:`/`rule:`/`conflict:`/`service:`/`entity:`/`qa:` convention in `../CLAUDE.md` §Documentation Rules. IDs are never reused or reassigned once published.

## Current Contents (Status Snapshot)

| Document | Covers | Depth |
|---|---|---|
| `modules/login-module.md` | Email/Password Login | 1 functionality, full detail (relocated, unchanged) |
| `modules/signup-module.md` | Email Sign-Up, Verification & First Login | 1 functionality, full detail (relocated, unchanged) |
| `modules/social-login-module.md` | Social Login Sign-Up/Sign-In | 1 functionality, full detail (relocated, unchanged) |
| `modules/feed-module.md` | Feed | 7 functionalities, full detail (relocated, unchanged) — reference template for future modules |
| `modules/community-management.md` | Community Management (all 27 sub-screens) | Structural pass complete; no feature-level deep-dives yet |
| `modules/community-management-settings.md` | Community Management → Settings (5 controls) | Full deep dive complete (added 2026-08-25); includes a CONFLICT DETECTED finding and CM-SET-001–008 |
| `modules/community-management-permissions.md` | Community Management → Permissions (3 surfaces: Community-Administration, Privileges, Restrictions) | Full deep dive complete (added 2026-08-25); includes the Permission Model hierarchy, all 32 Privileges groups, and CM-PERM-001–007 |
| `modules/community-management-notifications.md` | Community Management → Notifications (admin screen + user-level Notification Preferences) | Full deep dive complete (added 2026-08-25); includes live in-app evidence, the Mattermost-adjacent Chat-settings finding, and CM-NOTIF-001–007 |
| `modules/community-management-features.md` | Community Management → Feature Settings (32-feature registry across 4 groups) | Full deep dive complete (added 2026-08-25); includes the six-layer control distinction, the Content-Approval Feature-vs-Permission finding, the rename/per-Space-override discovery, and CM-FEATURE-001–007 |
| `architecture/module-dependency-map.md` | Modules touched during the Community Management pass | Populated from confirmed/observed dependencies only |
| `architecture/settings-dependency-map.md` | Community Management settings surfaces | Populated |
| `architecture/roles-permissions-map.md` | Full Privileges + Restrictions matrix | Populated (community-administration list + full per-feature matrix) |
| `architecture/notification-architecture.md` | Notification triggers, recipients, channels (two-systems overview) | Populated; several recipient/mechanism details TO BE CONFIRMED |
| `architecture/notification-event-catalog.md` | Per-event `NOTIF-<MODULE>-NNN` ID catalog | Populated 2026-08-25; most non-Feed-trigger events remain UNKNOWN/TO BE CONFIRMED |
| `architecture/notification-dependency-map.md` | Trigger-level notification dependency table | Populated 2026-08-25 |
| `architecture/feature-dependency-map.md` | Per-feature dependency table (Controlled By/Depends On/Permissions/Roles/Restrictions/Notifications/Related Modules) | Populated 2026-08-25; disabled-state relationships remain TO BE CONFIRMED for all 32 features |
| `architecture/knowledge-graph.md` | Merged visual + entity-relationship index of everything above | Populated — original entity tables (§1–§9) plus 5 new Mermaid-diagram sections (§10–§14) |
| `business-rules/community-management-rules.md` | 27 extracted Community Management rules (BR-001–BR-027) | Populated |

No module other than Login, Sign Up, Social Login, Feed, and Community Management has a dedicated file yet. Modules referenced only in passing (Directory, Events, Courses, Career Opportunities, Companies & Services, Fundraising Initiatives, Media Center, Newsletter, Offers, Spaces, Polls & Surveys, Ask & Offer Help, Huddle/Webinar, Admin Pages, and the platform-layer modules) exist in the dependency/graph documents only as **referenced targets**, not as documented modules in their own right. See `../CLAUDE.md` §Documentation Index for the recommended documentation order.

## Superseded / Orphaned Files (device-side cleanup needed)

These files exist at the project root on the device (`C:\networked-qa\`) but are now superseded by files inside this `docs/` tree. This session has no file-deletion capability on the device, so they could not be removed automatically — safe to delete manually once you've confirmed the `docs/` versions look right:

- `C:\networked-qa\modules\login-module.md`, `signup-module.md`, `social-login-module.md`, `feed-module.md` — now duplicated at `C:\networked-qa\docs\modules\` (relocated copies, content identical except corrected cross-links).
- `C:\networked-qa\community-management-knowledge-graph.md` — an early, now fully-superseded draft graph from before the merge; superseded by `C:\networked-qa\docs\architecture\knowledge-graph.md`.

`C:\networked-qa\knowledge-graph.md` (the original Effort-A graph) and `C:\networked-qa\CLAUDE.md` (the reconstructed file) will be **intentionally overwritten** at the root during final delivery, per the user's explicit merge approval — that is expected, not an orphan.
