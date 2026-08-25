# Knowledge Graph — `networked-qa`

> Purpose: a cross-entity ENTITY → RELATIONSHIP → ENTITY graph tying together everything documented in `modules/*.md`, so relationships that live in one module's "Dependencies" / "Cross-Module Impact" section don't have to be re-derived by reading every file.
>
> **Note on this file's history:** `CLAUDE.md`'s changelog states a version of this graph was built on 2026-08-24. That file was not present in the project folder when this version was created (2026-08-24, same session that registered the Feed module) — only `CLAUDE.md` and the three `modules/*.md` files existed on disk. This version reconstructs the graph from the confirmed facts already recorded in those three files, plus registers the new Feed module. If an earlier version of this file existed elsewhere and contained facts not present in the module records, it has not been merged in — only source-file facts are represented here.
>
> Legend: **VERIFIED** = confirmed by direct observation/testing · **USER_PROVIDED** = stated directly by the user · **INFERRED** = logically implied, not stated outright · **UNKNOWN** = not yet available · **NEEDS CONFIRMATION** = an open question to resolve. Every entity below carries a stable id (`module:x`, `screen:x`, `rule:x`, etc.) per `CLAUDE.md`'s Documentation Rules.
>
> Last updated: 2026-08-25 (§§11–14 and this review pass — see Changelog)
>
> **MERGE NOTE (2026-08-25):** This graph was originally built entirely from user-provided functionality descriptions (Login, Sign Up, Social Login, Feed), with no live application access — see the VERIFIED/USER_PROVIDED/INFERRED/UNKNOWN/NEEDS CONFIRMATION legend below. On 2026-08-25, this graph was merged with a second, independently-built architecture track that documented the Community Management module via live QA observation (`https://app.qa.networked.co`), using a parallel evidence scheme: CONFIRMED/OBSERVED/INFERRED/UNKNOWN/TO BE CONFIRMED. **Terminology bridge:** USER_PROVIDED ≈ CONFIRMED · VERIFIED ≈ OBSERVED · NEEDS CONFIRMATION ≈ TO BE CONFIRMED · INFERRED = INFERRED · UNKNOWN = UNKNOWN. Existing entries below keep their original tags — nothing was retagged. New material added on 2026-08-25 is clearly dated and uses the CONFIRMED/OBSERVED scheme, matching its source documents (`module-dependency-map.md`, `settings-dependency-map.md`, `roles-permissions-map.md`, `notification-architecture.md`, `../modules/community-management.md`) as well as the later companion files added the same day (`notification-event-catalog.md`, `notification-dependency-map.md`, `feature-dependency-map.md`) and the four per-area deep-dive files (`../modules/community-management-settings.md`, `-permissions.md`, `-notifications.md`, `-features.md`). Going forward, new documentation should use VERIFIED/USER_PROVIDED/INFERRED/UNKNOWN/NEEDS CONFIRMATION (the original, now-standard scheme — see `../../CLAUDE.md`).
>
> **IMPORTANT — separate incident, unrelated to the above:** the original `CLAUDE.md` for this project was accidentally overwritten on 2026-08-25 by the session that produced the Community Management track, before that session was aware this project already existed. It was not recoverable. The current `CLAUDE.md` is a reconstruction — see its own header note. This `knowledge-graph.md` file and all `modules/*.md` files were not affected and are fully intact.
---

## 1. Modules

| ID | Name | Status | Source |
|---|---|---|---|
| `module:login` | Login | 1 functionality documented (Email/Password Login) | `modules/login-module.md` |
| `module:signup` | Sign Up | 1 functionality documented (Email Sign-Up, Verification & First Login) | `modules/signup-module.md` |
| `module:social-login` | Social Login | 1 functionality documented (Social Login Sign-Up / Sign-In via Third-Party Provider) | `modules/social-login-module.md` |
| `module:feed` | Feed | 7 functionalities documented (Create Post, View Post / Feed Visibility, Rename and Remove Feed / Header Feature Management, Edit Post / Delete Post / Multi-Community Sharing, Post Actions Menu, Feed Engagement Permissions and Notifications, Feed Search and Filter) | `modules/feed-module.md` |
| `module:media-centre` | Media Centre | **UNDOCUMENTED** — new (2026-08-24), referenced by `module:feed`'s Post Actions Menu as the destination for "Pin to Media Centre" (file-type posts, permission-gated). No relationship to any other entity confirmed — [NEEDS CONFIRMATION] | — |
| `module:community` | Community | **UNDOCUMENTED** — referenced as a dependency by `module:login`, `module:signup`, and `module:social-login`; no record of its own exists — [NEEDS CONFIRMATION] | — |
| `module:community-management` | Community Management | **DOCUMENTED (2026-08-25)** — full 27-screen breakdown now recorded in `../modules/community-management.md`, with dedicated matrices in `roles-permissions-map.md`, `settings-dependency-map.md`, and `notification-architecture.md`. Confirms, item-for-item, `module:feed`'s references to Roles & Permissions ("View Feed" = Feed→View privilege; "Add Likes"/"Add/View Comments"/"Share"/"Filter" = the matching Feed sub-privileges), Notification Settings, 2-Step Posting (= "Enable Two Step Posting"), and Community Setting ("Who can view community" ≈ Settings→"Who can view the content?"; "Who can discover this community" = Settings→discoverability, confirmed as its own distinct field, not a restatement). Relationship to `module:community` — see updated note on `conflict:community-vs-community-management` below — [OBSERVED, 2026-08-25] | `../modules/community-management.md` |
| `module:space` | Space | **UNDOCUMENTED** — new (2026-08-24), introduced by `module:feed`'s Rename/Remove functionality as a scoping level alongside Community (a rename can apply at Community level, Space level, or both). Relationship to `module:community` / `module:community-management` is UNKNOWN — [NEEDS CONFIRMATION] | — |
| `entity:top-header-navigation` | Top Header Section / Navigation | **UNDOCUMENTED** — new (2026-08-24), the shared UI chrome hosting toggleable "features" (Feed is the named example). May host a generic Rename/Remove/Add mechanism shared by other features, not exclusive to Feed — [NEEDS CONFIRMATION] | — |
| `module:discover` | Discover | **UNDOCUMENTED** — referenced by `module:feed`; a toggleable feature that, when enabled for a module, offers to surface a post in a "Mobile Discover" section. Has its own "community visibility" scope setting (e.g. "Only community members," added 2026-08-24) gating outside-of-community access to Discover-surfaced posts — [NEEDS CONFIRMATION] | — |
| `module:notifications` | Email/Notification delivery | **UNDOCUMENTED** — referenced as a dependency by `module:signup` (verification email); scope expanded (2026-08-24) by `module:feed` to also cover in-app and mobile-badge notifications with configurable recipients (Owner / all members / role-based); provider name unconfirmed — [NEEDS CONFIRMATION] | — |
| `module:oauth-provider` | Third-party OAuth/identity provider(s) | **UNDOCUMENTED** — referenced by `module:social-login`; which provider(s) (Google/Facebook/Apple/etc.) is UNKNOWN — [NEEDS CONFIRMATION] | — |
| `service:ai-content-assist` | AI content-writing assistant | **UNDOCUMENTED** — new (2026-08-24), referenced by `module:feed` ("ask AI to Write Content"); provider/mechanism UNKNOWN — [NEEDS CONFIRMATION] | — |
| `module:follow` | Follow / Subscribe feature | **UNDOCUMENTED** — new (2026-08-24), implied solely by `module:feed`'s "Following" Feed-filter category (Functionality #7); no other trace of a follow/subscribe mechanism exists anywhere in the project — [NEEDS CONFIRMATION] | — |

## 2. Screens

| ID | Description | Used by |
|---|---|---|
| `screen:social-login-landing` | Landing screen at `https://app.qa.networked.co/social-login` — shows social-provider buttons + "Continue with Email" button | `module:login`, `module:signup`, `module:social-login` |
| `screen:auth-tabs` | Login / Sign up tabbed screen, shown after clicking "Continue with Email" | `module:login`, `module:signup` |
| `screen:create-community` | "Create Community" section, landed on after first successful login post-signup | `module:signup` (destination); relationship to `module:login`'s "own community" destination is **unconfirmed** — see [Conflicts Log](#6-conflicts--open-ambiguities-log) |
| `screen:login-page` | `https://app.qa.networked.co/login` — given as the reference entry point for reaching the Feed module's Create Post functionality | `module:feed`; **conflicts with** `screen:social-login-landing` (`/social-login`), the previously documented Login-module entry point — see `conflict:login-url-mismatch` |
| `screen:feed` | The Feed screen itself (post list, "Add"/"Share a Post", "3 dots" menu) | `module:feed` — exact URL/name UNKNOWN |
| `screen:create-post-popup` | Create Post composer popup (rich text, AI-write, attachments, scheduling, Discover opt-in) | `module:feed` |
| `screen:post-options-popup` | "3 dots" popup listing Ask and Offer Help, Polls and Survey, and the 4 opportunity types | `module:feed` |
| `screen:set-permission` | "Set Permission" screen under Community Management → Roles and Permissions, includes a "View Feed" checkbox | `module:feed`, `module:community-management` |
| `screen:community-setting` | "Community Setting" screen under Community Management, with "Who can view community" / "Who can view content" controls. A 2026-08-24 follow-up names two settings with confirmed options (Internet Users / Only Community Members): "Who can discover this community" and "Who Can view the Community" — very likely restatements of Discover's community-visibility scope and "Who can view community" respectively, though not explicitly confirmed as identical | `module:feed`, `module:community-management` |
| `screen:add-remove-feature` | "Add / Remove Feature" screen under Community Management, where an Admin restores a previously-removed header feature | `module:feed`, `module:community-management` |
| `screen:top-header` | Top Header Section — nav bar hosting toggleable features (e.g. Feed), with a hover-triggered 3-dot Rename/Remove menu per feature | `module:feed`, `entity:top-header-navigation` |
| `screen:post-actions-menu` | Per-post "3 dots" menu: Edit, Copy Link, Save, Pin, Delete, Pin to Media Centre, Report This Post | `module:feed` |
| `screen:feed-search-filter` | Feed keyword-search field plus a fixed 15-category filter list (Recent, Pinned, Saved, Scheduled Post, Following, Updated, Polls, Survey, Intros, Advice, Recommendation, Help, Events, Career opportunities, Fundraising, Company and services) | `module:feed` |

## 3. Users / Roles

| ID | Description | Source |
|---|---|---|
| `user:new-user` | A user without an existing account | `module:signup`, `module:social-login` |
| `user:existing-user` | A user who already holds an account (and, per stated behavior, already belongs to a community) | `module:login`, `module:social-login` |
| `role:community-admin` | "Community Admin" — can post with no restriction (Functionality #1) | `module:feed` |
| `role:admin-user-role` | "Admin User role" — can delete own and others' posts (Functionality #4). Relationship to `role:community-admin` is UNCONFIRMED — see `conflict:feed-role-terminology` | `module:feed` |
| `role:community-owner` | "Community Owner" — can delete own and others' posts (Functionality #4). First explicit "Owner" role named in the project; relationship to the "own community" concept in Login/Sign Up/Social Login is UNCONFIRMED | `module:feed` |
| `role:post-admin` | "Post Admin" — can Edit and Delete their own post (Functionality #4). Possibly just means "the post's author" rather than a distinct role — UNCONFIRMED | `module:feed` |

Beyond the four Feed-specific role labels above (themselves unreconciled with each other — see `conflict:feed-role-terminology`), no named community-wide roles (Owner, Admin, Member, etc.) are confirmed anywhere in the auth modules — **NEEDS CONFIRMATION** (flagged independently in Login, Sign Up, and Social Login).

> **Update (2026-08-25, OBSERVED via live QA):** Named community-wide roles ARE confirmed to exist, resolving part of the open question above — the Community Management → Roles and Permissions screen shows five roles in live data: **Owner** (fixed super-role, not user-editable), **Admin**, **Moderator**, **Contributor**, **Viewer**, plus support for admin-defined custom roles. Whether `role:community-admin`, `role:admin-user-role`, `role:community-owner`, and `role:post-admin` (below, from Feed) map onto these five is still [NEEDS CONFIRMATION] — `role:community-owner` plausibly maps to the platform's fixed **Owner** role, and `role:community-admin`/`role:admin-user-role` plausibly both map to **Admin**, but this has not been confirmed with the product owner and should not be treated as settled. Full role/privilege detail: `roles-permissions-map.md`.

## 4. Business Rules

| ID | Rule | Module |
|---|---|---|
| `rule:no-duplicate-email` | An email that already has an account cannot create a new one via Sign Up | `module:signup` |
| `rule:tc-required` | Terms & Conditions acceptance is required to sign up | `module:signup` |
| `rule:verify-before-login` | Login is blocked until the account's email is verified | `module:signup` (stated); **not independently confirmed by `module:login`'s own record** — see [Conflicts Log](#6-conflicts--open-ambiguities-log) |
| `rule:login-to-own-community` | Successful login (Login module) routes the user to their own community | `module:login` |
| `rule:signup-first-login-to-create-community` | The first post-verification login routes the user to "Create Community" | `module:signup` |
| `rule:social-new-user-creates-community` | A new user via Social Login may sign up and creates their own community | `module:social-login` |
| `rule:social-existing-user-redirect-community` | An existing user via Social Login is redirected to the community they already belong to | `module:social-login` |
| `rule:feed-admin-unrestricted` | Community Admin can post to Feed with no restriction | `module:feed` |
| `rule:feed-view-then-post` | A role must have Feed visibility before a user in that role can post to it | `module:feed` |
| `rule:feed-post-scope-config` | Admin Settings can scope who may post: All community members / By specific User / Only Super Admin | `module:feed` |
| `rule:feed-two-step-approval` | When 2-Step Posting is enabled, a new post requires Admin approval before other members can view it; when disabled, it's visible immediately | `module:feed` |
| `rule:feed-scheduled-visibility` | A scheduled post becomes visible to other users only at the scheduled time | `module:feed` |
| `rule:feed-discover-optin` | If Discover is enabled for the module, each post is asked whether it should also post to Discover, controlling Mobile Discover-section visibility | `module:feed` |
| `rule:feed-view-feed-checkbox` | A user can see Feed posts only if their role's "View Feed" checkbox (Roles and Permissions → Set Permission) is checked | `module:feed` |
| `rule:feed-community-visibility-gates-content` | Whether a post is visible to logged-in vs. logged-out users is governed by Community Setting's "Who can view community" / "Who can view content." Confirmed (2026-08-24) options for the likely-same "Who Can view the Community" setting: Internet Users / Only Community Members | `module:feed` |
| `rule:feed-discover-members-only` | If Discover's community-visibility setting is "Only community members," users outside the community cannot see the post, including via Discover. Confirmed (2026-08-24) options for the likely-same "Who can discover this community" setting: Internet Users / Only Community Members | `module:feed` |
| `rule:feed-admin-only-restore` | Only an Admin, via Community Management → Add/Remove Feature, can restore a previously-removed header feature | `module:feed` |
| `rule:feed-rename-scope-checkbox` | A feature rename can be scoped to the Community level, the Space level, or both simultaneously via a checkbox | `module:feed` |
| `rule:feed-multi-destination-sharing` | A post can be shared, at Create or Edit time, to own community, one or more Spaces, and other communities the user belongs to | `module:feed` |
| `rule:feed-discover-toggle-editable` | Discover can be enabled/disabled at both Create time and Edit time, not just Create | `module:feed` |
| `rule:feed-edit-own-post-only` | Post Admin (post author) can Edit their own post; no other role is stated as able to edit another user's post | `module:feed` |
| `rule:feed-delete-role-hierarchy` | Post Admin can delete own post only; Admin User role and Community Owner can delete own or others' posts | `module:feed` |
| `rule:feed-post-menu-scope` | Edit/Delete: own post only; Copy Link/Save/Pin: any post; Pin to Media Centre: file-type posts + permission; Report: other users' posts + permission | `module:feed` |
| `rule:feed-share-link-cross-state` | A copied post link works in both logged-in and logged-out states, and can lead a logged-out visitor into Sign Up or Login | `module:feed` |
| `rule:feed-admin-permission-exempt` | Community Admin requires no permission for Add Likes, Add/View Comments, Share, or Filter; all other users are subject to them | `module:feed` |
| `rule:feed-like-notifies-post-admin` | Liking a post notifies the Post Admin (post author) via Email + in-app | `module:feed` |
| `rule:feed-comment-notifies-post-admin` | Commenting on a post notifies the Post Admin (post author) via Email + in-app | `module:feed` |
| `rule:feed-reply-notifies-commenter` | Replying to another user's comment notifies that commenter via Email + in-app | `module:feed` |
| `rule:feed-tag-notifies-tagged-user` | Tagging a user in a comment or reply notifies that user via Email + in-app | `module:feed` |
| `rule:feed-filter-category-list` | The Feed can be filtered by a fixed list of 15 named categories: Recent, Pinned, Saved, Scheduled Post, Following, Updated, Polls, Survey, Intros, Advice, Recommendation, Help, Events, Career opportunities, Fundraising, Company and services | `module:feed` |
| `rule:feed-keyword-search` | The Feed can be searched by free-text keyword, independent of (or possibly combined with — unconfirmed) category filtering | `module:feed` |

## 5. Relationships (Entity → Relationship → Entity)

| From | Relationship | To | Confidence |
|---|---|---|---|
| `module:login` | shares_screen | `screen:social-login-landing` | USER_PROVIDED |
| `module:signup` | shares_screen | `screen:social-login-landing` | USER_PROVIDED |
| `module:social-login` | shares_screen | `screen:social-login-landing` | USER_PROVIDED |
| `module:login` | shares_screen | `screen:auth-tabs` | USER_PROVIDED |
| `module:signup` | shares_screen | `screen:auth-tabs` | USER_PROVIDED |
| `module:signup` | routes_to_on_success | `screen:create-community` | USER_PROVIDED |
| `module:login` | routes_to_on_success | "own community" (not yet modeled as `module:community` screen) | USER_PROVIDED |
| `module:social-login` (new-user branch) | creates | `module:community` | USER_PROVIDED |
| `module:social-login` (existing-user branch) | routes_to | `module:community` | USER_PROVIDED |
| `module:login` | depends_on | `module:community` | INFERRED |
| `module:signup` | depends_on | `module:community` | INFERRED |
| `module:signup` | depends_on | `module:notifications` | USER_PROVIDED (verification email is sent) |
| `module:social-login` | depends_on | `module:oauth-provider` | INFERRED |
| `module:signup` | depends_on | `module:login` | USER_PROVIDED (post-verification login uses Login's mechanism) |
| `module:social-login` (existing-user branch) | possibly_reuses | `module:login` | NEEDS CONFIRMATION (unresolved in all three source records) |
| `module:feed` | referenced_entry_point | `screen:login-page` | USER_PROVIDED |
| `module:feed` | has_screen | `screen:feed`, `screen:create-post-popup`, `screen:post-options-popup` | USER_PROVIDED |
| `module:feed` | depends_on | `module:community-management` | USER_PROVIDED |
| `module:feed` | depends_on | `module:discover` | USER_PROVIDED |
| `module:feed` | depends_on | `service:ai-content-assist` | USER_PROVIDED |
| `module:feed` | depends_on | `module:notifications` | USER_PROVIDED (email, in-app, mobile badge) |
| `module:feed` | uses_embed_providers | YouTube, Vimeo, Loom, Spotify (named explicitly) | USER_PROVIDED |
| `module:community-management` | possibly_same_as | `module:community` | NEEDS CONFIRMATION — see `conflict:community-vs-community-management` |
| `screen:login-page` | possibly_same_as | `screen:social-login-landing` | NEEDS CONFIRMATION — see `conflict:login-url-mismatch` |
| `module:feed` | has_screen | `screen:set-permission`, `screen:community-setting` | USER_PROVIDED |
| `module:feed` | viewing_gated_by | `rule:feed-view-feed-checkbox`, `rule:feed-community-visibility-gates-content`, `rule:feed-discover-members-only` | USER_PROVIDED |
| `module:discover` | configured_by | `module:community-management` (community-visibility scope) | USER_PROVIDED |
| `module:feed` (View Post) | depends_on | `module:feed` (Create Post) | USER_PROVIDED (a post must be created/published before it can be viewed) |
| `module:feed` | has_screen | `screen:add-remove-feature`, `screen:top-header` | USER_PROVIDED |
| `module:feed` | depends_on | `module:space` | USER_PROVIDED (rename scoping) |
| `module:feed` | depends_on | `entity:top-header-navigation` | USER_PROVIDED |
| `screen:add-remove-feature` | restore_access_restricted_to | Admin | USER_PROVIDED (`rule:feed-admin-only-restore`) |
| `entity:top-header-navigation` | possibly_shared_by | other (unnamed) features beyond Feed | NEEDS CONFIRMATION — Admin control is named generically ("Add / Remove Feature") |
| `module:feed` | depends_on | `module:space` (as sharing destination, not just rename scope) | USER_PROVIDED |
| `role:post-admin` | possibly_same_as | post author (not a distinct role) | NEEDS CONFIRMATION |
| `role:admin-user-role` | possibly_same_as | `role:community-admin` | NEEDS CONFIRMATION — see `conflict:feed-role-terminology` |
| `role:community-owner` | possibly_relates_to | `module:community` ("own community" concept in auth modules) | NEEDS CONFIRMATION |
| `module:login`, `module:social-login` | membership_clarified_by | `module:feed` (confirms multi-community membership is possible) | USER_PROVIDED — partially resolves (but does not close) each module's own "multiple communities" open question |
| `module:feed` | has_screen | `screen:post-actions-menu` | USER_PROVIDED |
| `module:feed` | depends_on | `module:media-centre` | USER_PROVIDED |
| `module:login`, `module:signup` | entry_point_clarified_by | `module:feed` (a copied post link offers inline Sign Up/Login to a logged-out visitor) | USER_PROVIDED — partially answers each module's own "other entry points" open question |
| `screen:post-actions-menu` | interacts_with | `rule:feed-discover-members-only` | NEEDS CONFIRMATION — see `conflict:feed-share-link-bypasses-visibility` |
| `module:feed` | possibly_duplicates | "Collaborate" (Functionality #6) vs. `rule:feed-multi-destination-sharing` (Functionality #4) | NEEDS CONFIRMATION — see `conflict:feed-collaborate-vs-sharing` |
| `screen:post-actions-menu` | extended_by | QR code sharing (Functionality #6) | USER_PROVIDED — extends `rule:feed-share-link-cross-state` |
| `role:post-admin` | receives_notification_via | `rule:feed-like-notifies-post-admin`, `rule:feed-comment-notifies-post-admin` | USER_PROVIDED |
| "Who can discover this community" | possibly_same_as | `rule:feed-discover-members-only` (Discover's community-visibility scope) | NEEDS CONFIRMATION — near-identical wording, not explicitly confirmed identical |
| "Who Can view the Community" | possibly_same_as | `rule:feed-community-visibility-gates-content`'s "Who can view community" | NEEDS CONFIRMATION — near-identical wording, not explicitly confirmed identical |
| `module:feed` | has_screen | `screen:feed-search-filter` | USER_PROVIDED |
| `rule:feed-filter-category-list` | gated_by (likely) | `rule:feed-admin-permission-exempt`'s "Filter" permission | NEEDS CONFIRMATION — Functionality #7 supplies the concrete list; the permission link itself is inferred, not restated |
| `rule:feed-filter-category-list` (Pinned) | maps_to | `rule:feed-post-menu-scope` (Pin action) | USER_PROVIDED |
| `rule:feed-filter-category-list` (Saved) | maps_to | `rule:feed-post-menu-scope` (Save action) | USER_PROVIDED |
| `rule:feed-filter-category-list` (Scheduled Post) | maps_to | `rule:feed-scheduled-visibility` | USER_PROVIDED |
| `rule:feed-filter-category-list` (Polls, Survey, Intros, Advice, Recommendation, Help, Events, Career opportunities, Company and services) | maps_to | Functionality #1's Polls and Survey / Ask and Offer Help / Opportunity post types | INFERRED — six of nine map cleanly; "Kudos" is absent, see `conflict:feed-kudos-filter-missing` |
| `rule:feed-filter-category-list` (Fundraising) | possibly_same_as | Functionality #1's "Fundraising initiatives" Opportunity type | NEEDS CONFIRMATION — wording differs slightly |
| `rule:feed-filter-category-list` (Following) | depends_on | `module:follow` | USER_PROVIDED (category named) + INFERRED (implies an undocumented Follow feature exists) |
| `rule:feed-filter-category-list` (Updated) | possibly_relates_to | `rule:feed-edit-own-post-only` (Edit Post) | NEEDS CONFIRMATION |

## 6. Conflicts / Open Ambiguities Log

These mirror the "Known Critical Constraints" already surfaced in `CLAUDE.md`; recorded here with stable ids for cross-referencing.

- **`conflict:destination-ambiguity`** — `module:login` and `module:social-login`'s existing-user branch both land users on "their own community"; `module:signup`'s first login lands on "Create Community." Whether these are the same destination is unconfirmed.
- **`conflict:duplicate-community-creation`** — `module:signup` and `module:social-login`'s new-user branch both appear to create a community; whether this is one shared feature or two separate implementations is unconfirmed.
- **`conflict:verification-gate-one-sided`** — `module:signup` states login is blocked pre-verification (`rule:verify-before-login`); `module:login`'s own record does not independently confirm enforcing this.
- **`conflict:email-uniqueness-scope`** — Whether `module:signup` and `module:social-login` share a single account/email-uniqueness pool is unconfirmed.
- **`conflict:no-api-docs`** — No API or error-handling documentation exists for any module; blocks negative-path test design and backend-level automation project-wide.
- **`conflict:no-permission-model`** — No permissions/role model exists for any module; blocks role-based test design.
- **`conflict:login-url-mismatch`** *(new, 2026-08-24)* — The reference link given for reaching `module:feed`'s Create Post functionality is `https://app.qa.networked.co/login`; `module:login`'s own documented entry point is `https://app.qa.networked.co/social-login`. Unresolved whether these are the same screen, two valid entry points, or a discrepancy needing a fix — affects entry-point/navigation test design for both modules.
- **`conflict:community-vs-community-management`** *(new, 2026-08-24)* — `module:feed` references "Community Management" (Admin Settings, Roles and Permissions, Notification Settings, 2-Step Posting) as a distinct concept; `module:login`/`module:signup`/`module:social-login` reference "Community" as the destination a user lands on or creates. Whether these are the same underlying entity under two names, or genuinely distinct, is unconfirmed.
  - **Update (2026-08-25, INFERRED from live QA, NOT yet product-confirmed):** exploring the live app suggests these are two distinct-but-related concepts, not two names for one thing — `module:community` is the tenant/instance a user belongs to (what you join, land on, or create); `module:community-management` (`../modules/community-management.md`) is the admin console *for configuring* that instance. This is a reasonable reading of what was observed, not a confirmed product statement — status remains NEEDS CONFIRMATION until the product owner verifies it explicitly.
- **`conflict:feed-visibility-precedence`** *(new, 2026-08-24)* — Feed post visibility is gated by three independently-described layers (`rule:feed-view-feed-checkbox`, `rule:feed-community-visibility-gates-content`, `rule:feed-discover-members-only`, plus `rule:feed-two-step-approval` from Create Post). No source states whether these combine as a strict AND, or whether one layer can override another. Blocks full negative-path test design for Feed visibility until product clarifies.
- **`conflict:feed-header-permission-gap`** *(new, 2026-08-24)* — Create Post and View Post both have explicit, described role/permission gates; the Rename/Remove-Feed header action does not — it's described only as something "User" can do. Given the project's established pattern of fine-grained Roles & Permissions, this may be an intentional open capability or a documentation gap — unconfirmed either way.
- **`conflict:feed-header-scope-ambiguity`** *(new, 2026-08-24)* — The Admin restore control is named generically "Add / Remove Feature" (not "Add / Remove Feed"), suggesting the Rename/Remove mechanism may apply to header features generally, not just Feed. Unconfirmed whether this functionality belongs solely under `module:feed` or should become its own Navigation/Header-Management record.
- **`conflict:feed-role-terminology`** *(new, 2026-08-24)* — Feed functionalities now use four distinct role/actor labels — "Community Admin" (Functionality #1, unrestricted posting), "Post Admin" (Functionality #4, edit/delete own post), "Admin User role" (Functionality #4, delete any post), and "Community Owner" (Functionality #4, delete any post) — with no stated mapping between them. Materially affects the permission test matrix until product clarifies which of these are the same role under different names.
- **`conflict:feed-edit-delete-asymmetry`** *(new, 2026-08-24)* — Admin User role and Community Owner are stated to be able to Delete others' posts, but no role besides the post's own author (Post Admin) is stated as able to Edit another user's post. Unconfirmed whether this asymmetry is intentional.
- **`conflict:feed-share-link-bypasses-visibility`** *(new, 2026-08-24)* — Functionality #5 confirms a copied post link works in both logged-in and logged-out states, but does not state whether it bypasses Discover's "Only community members" scope (`rule:feed-discover-members-only`) for a visitor outside the community. Unresolved — bears on both feature correctness and access-control test design.
- **`conflict:feed-collaborate-vs-sharing`** *(new, 2026-08-24)* — Functionality #6 describes "Collaborate" (posting with other communities/Spaces) in near-identical terms to Functionality #4's `rule:feed-multi-destination-sharing`. Unconfirmed whether these are the same mechanism described twice, or two distinct features.
- **`conflict:feed-notification-channel-gap`** *(new, 2026-08-24)* — Functionality #6's Like/Comment/Reply/Tag notifications are stated as Email + in-app only; Functionality #1's Notification Settings names a third channel (mobile Badge) not mentioned here. Unconfirmed whether Badge notifications also fire for these four events.
- **`conflict:feed-kudos-filter-missing`** *(new, 2026-08-24)* — Functionality #1 names five "Ask and Offer Help" subtypes (Intro, Recommendation, Kudos, Advice, Help); Functionality #7's Feed filter list names only four of them (Intros, Advice, Recommendation, Help) — "Kudos" is absent. Unconfirmed whether Kudos posts are intentionally non-filterable, filed under a different category, or this is an omission in what was provided. Bears on filter-coverage test design.
- **`conflict:feed-following-undocumented`** *(new, 2026-08-24)* — Functionality #7's "Following" filter category is the only mention of a follow/subscribe concept anywhere in this project; no module, screen, or business rule describing how following works (who/what can be followed, how it's triggered) exists. Recorded as a new undocumented dependency (`module:follow`) rather than assumed to work like a typical social-follow feature.

## 7. QA Areas

No QA-knowledge checklist files (`modules/*-qa-knowledge.md`, referenced in `CLAUDE.md`'s Knowledge Base Structure) exist on disk yet for any module, including Feed. This graph has no `qa:x` entities to reference until those are created.

## 8. Dependency Map (summary)

```
screen:social-login-landing ← module:login, module:signup, module:social-login
screen:login-page           ← module:feed (reference link)  [conflicts with screen:social-login-landing]
screen:auth-tabs            ← module:login, module:signup
screen:feed, screen:create-post-popup, screen:post-options-popup, screen:set-permission, screen:community-setting, screen:add-remove-feature, screen:top-header, screen:post-actions-menu ← module:feed
module:media-centre           ← module:feed                                      [UNDOCUMENTED module; new 2026-08-24]
module:community            ← module:login, module:signup, module:social-login   [UNDOCUMENTED module]
module:community-management ← module:feed                                        [DOCUMENTED 2026-08-25 — see ../modules/community-management.md; distinct from module:community per updated conflict note]
module:community-management → controls → module:feed, module:directory, module:spaces, module:events, ... (all Feature-registry modules)  [OBSERVED 2026-08-25 — full table in module-dependency-map.md]
module:discover              ← module:feed                                       [UNDOCUMENTED module]
module:notifications        ← module:signup, module:feed                         [UNDOCUMENTED module; scope expanded by Feed]
module:oauth-provider       ← module:social-login                                [UNDOCUMENTED module]
module:space                 ← module:feed (rename scope + sharing destination)  [UNDOCUMENTED module]
entity:top-header-navigation ← module:feed                                       [UNDOCUMENTED UI concept; new 2026-08-24; possibly shared by other features]
service:ai-content-assist   ← module:feed                                        [UNDOCUMENTED service]
module:follow                 ← module:feed ("Following" filter category)        [UNDOCUMENTED module; new 2026-08-24; no other trace in project]
module:login                ← module:signup (post-verification login), module:social-login (unconfirmed reuse), module:feed (unconfirmed shared entry point)
```

## 9. Workflow Map (summary)

- **Email onboarding:** `screen:social-login-landing` → "Continue with Email" → `screen:auth-tabs` (Sign up) → submit → `module:notifications` (verification email) → verify → log in via `module:login` → `screen:create-community`.
- **Email login:** `screen:social-login-landing` → "Continue with Email" → `screen:auth-tabs` (Login) → submit → "own community."
- **Social auth:** `screen:social-login-landing` → provider button → `module:oauth-provider` → branch (new: signup + `module:community` creation / existing: redirect to `module:community`).
- **Feed — Create Post:** log in (`screen:login-page`, relationship to `screen:social-login-landing` unconfirmed) → `screen:feed` → "Add"/"Share a Post" (or "3 dots" for Ask and Offer Help / Polls and Survey / Opportunities) → `screen:create-post-popup` (write/AI-write, rich-text format, attach media/links/emoji, optional schedule, optional Discover opt-in via `module:discover`) → submit → branch on `rule:feed-two-step-approval` (immediate visibility vs. pending Admin approval via `module:community-management`) → notify per `module:notifications` settings.
- **Feed — View Post:** post published (Create Post, above) → viewer opens `screen:feed` (or Discover) → check `rule:feed-view-feed-checkbox` (`screen:set-permission`) → check `rule:feed-community-visibility-gates-content` (`screen:community-setting`, logged-in/logged-out) → if Discover-opted, check `rule:feed-discover-members-only` → if all pass, post is visible; viewer scrolls top to bottom to see all visible posts. Precedence across these checks is `conflict:feed-visibility-precedence` — unresolved.
- **Feed — Rename/Remove header feature:** hover `screen:top-header` Feed item → 3-dot menu → "Remove Feature" (hides from `screen:top-header`, presumed community/space-wide) or "Restore" via Admin at `screen:add-remove-feature` (`rule:feed-admin-only-restore`) → "Rename Feature" → optional checkbox applies new label at Community level, `module:space` level, or both (`rule:feed-rename-scope-checkbox`). General-user permission scope for this action is `conflict:feed-header-permission-gap` — unresolved; whether this applies beyond Feed is `conflict:feed-header-scope-ambiguity` — unresolved.
- **Feed — Edit/Delete/Share:** `role:post-admin` opens own post → edits content and/or `rule:feed-multi-destination-sharing` (own community / `module:space` / other communities) and/or `rule:feed-discover-toggle-editable` → saves. Delete: `role:post-admin` (own post only), `role:admin-user-role`, or `role:community-owner` (any post) per `rule:feed-delete-role-hierarchy`. Role mapping is `conflict:feed-role-terminology` — unresolved; edit/delete asymmetry is `conflict:feed-edit-delete-asymmetry` — unresolved. Confirms multi-community membership (see `module:login`/`module:social-login` `membership_clarified_by` edge above).
- **Feed — Post Actions Menu:** click 3 dots on `screen:post-actions-menu` → `rule:feed-post-menu-scope` filters options by ownership/permission/post-type → Edit/Delete (own post, → Functionality #4) | Copy Link (`rule:feed-share-link-cross-state`, any post, works logged-in/out, offers Sign Up/Login → `module:login`/`module:signup` `entry_point_clarified_by` edge) | Save (adds to per-user saved-posts filter) | Pin (surfaces at top of Feed, filterable) | Pin to Media Centre (file-type posts + permission → `module:media-centre`) | Report (other users' posts + Roles-and-Permissions-gated). Whether Copy Link bypasses `rule:feed-discover-members-only` is `conflict:feed-share-link-bypasses-visibility` — unresolved.
- **Feed — Engagement (Like/Comment/Reply/Collaborate/Share/Filter):** user with the relevant permission (`rule:feed-admin-permission-exempt` exempts Community Admin) → Like → `rule:feed-like-notifies-post-admin`; Comment → `rule:feed-comment-notifies-post-admin`; Reply → `rule:feed-reply-notifies-commenter`; Tag → `rule:feed-tag-notifies-tagged-user`; Collaborate (possibly = Functionality #4 sharing, `conflict:feed-collaborate-vs-sharing` — unresolved); Share incl. QR code (extends `screen:post-actions-menu`'s Copy Link); Filter. Whether Badge notifications also apply is `conflict:feed-notification-channel-gap` — unresolved.
- **Feed — Search and Filter:** viewer at `screen:feed` → `screen:feed-search-filter` → enters keyword (`rule:feed-keyword-search`) and/or selects a category from `rule:feed-filter-category-list` → Feed narrows to matching posts. Category-to-concept mapping: Pinned/Saved → `rule:feed-post-menu-scope`; Scheduled Post → `rule:feed-scheduled-visibility`; Polls/Survey/Intros/Advice/Recommendation/Help/Events/Career opportunities/Company and services → Functionality #1's post types; Fundraising → possibly Functionality #1's "Fundraising initiatives" (unconfirmed); Following → `module:follow` (undocumented); Updated → possibly Edit Post (unconfirmed). Gating of this feature by `rule:feed-admin-permission-exempt`'s "Filter" permission is inferred, not restated. Missing "Kudos" category is `conflict:feed-kudos-filter-missing` — unresolved; "Following" implying an undocumented feature is `conflict:feed-following-undocumented` — unresolved.

---


## 10. Community Management — Visual Diagrams *(added 2026-08-25, OBSERVED via live QA)*

The sections above (1–9) use the project's original entity-ID notation. This section adds a visual layer for the newly-documented Community Management module and its cross-cutting relationships, expressed as Mermaid diagrams. Full backing detail for every node below lives in `module-dependency-map.md`, `settings-dependency-map.md`, `roles-permissions-map.md`, and `notification-architecture.md` — this section is an index, not a duplicate.

### 10.1 Platform Layer vs. Community Layer

```mermaid
graph TB
    User["User Account (one login)"]
    Platform["PLATFORM LAYER\nExplore, Billing, Profile,\nNotifications Inbox, Messages"]
    CommunityA["Community Instance A\n(module:community)"]
    CommunityB["Community Instance B\n(module:community)"]

    User -->|belongs to N| Platform
    Platform -->|Explore: discover/create| CommunityA
    Platform -->|Explore: discover/create| CommunityB
    Platform -->|Billing: platform subscription per community| CommunityA
    CommunityA -->|expired plan gates access| Blocked["Community fully inaccessible"]

    classDef platform fill:#5B8DEF,stroke:#3A64B0,color:#fff
    classDef community fill:#4FAE7C,stroke:#2E7D53,color:#fff
    classDef blocked fill:#D9534F,stroke:#A93A36,color:#fff
    class Platform platform
    class CommunityA,CommunityB community
    class Blocked blocked
```

### 10.2 module:community-management Internal Structure

```mermaid
graph TD
    CM[module:community-management]
    CM --> CS[Community Settings group]
    CM --> BR[Branding group]
    CM --> MO[Monetization group]
    CM --> CMod[Content Moderation group]
    CM --> GR[Growth group]
    CM --> UM[User Management group]
    CM --> AS[Advanced Settings group]
    CM --> PF[Profile Fields group]
    CM --> AN[Analytics group]
    CM --> OT[Other group]

    CS --> General & Settings & Permissions & IdentityVerification & Notifications & Emails & Features
    BR --> Domain & AdvBranding[Advanced Branding] & Landing[Landing Page] & Website
    MO --> Stripe[Connect Stripe] & Plans[Membership Plans] & PayHist[Payment History]
    CMod --> Reported[Reported Content] & Pending[Content Pending Approval]
    GR --> Invite & ManageInv[Manage Invitation]
    UM --> CurrentUsers[Current Users] & Subscriber & Applications & Referrals
    AS --> RolesPerm[Roles and Permissions] & Customizations
    PF --> CustomFields[Custom Fields] & FieldLayouts[Field Layouts]
    AN --> Dashboard
    OT --> AppStore[App Store] & CommFeedback[Community Feedback]
```

### 10.3 Bridging module:feed to module:community-management (resolves several `[NEEDS CONFIRMATION]` items in Sections 1 and 5 above)

```mermaid
graph LR
    ViewFeedCheckbox["screen:set-permission\n'View Feed' checkbox"] -->|OBSERVED: matches| FeedViewPriv["roles-permissions-map.md\nFeed to View privilege"]
    TwoStepPosting["rule:feed-two-step-approval"] -->|OBSERVED: matches| EnableTwoStep["Community Management to Permissions\n'Enable Two Step Posting'"]
    CommunitySetting["screen:community-setting\n'Who can view community/content'"] -->|OBSERVED: matches| SettingsScreen["Community Management to Settings\ndiscoverability + content visibility fields"]
    AddRemoveFeature["screen:add-remove-feature"] -->|OBSERVED: matches| FeaturesScreen["Community Management to Features\nenable/disable + rename registry"]
    FeedNotifSettings["module:notifications\n(email, in-app, badge)"] -->|OBSERVED: matches| NotifScreen["Community Management to Notifications\nper-type In-App/Email matrix"]
```

### 10.4 Worked Example — "Create Post" Cross-Module Trace (template for all future feature documentation)

```mermaid
graph TD
    Post[FEATURE: Create Post on Feed]
    F1[Features: Feed enabled?] -->|SETTING controls MODULE| Post
    F2[Billing plan includes Feed bundle?] -->|SETTING controls MODULE, TO BE CONFIRMED| Post
    F3[Roles and Permissions: Feed to Post privilege] -->|ROLE has PERMISSION| Post
    F4[Permissions: Who can post content?] -->|PERMISSION controls FEATURE| Post
    F5[Permissions: Enable Two Step Posting?] -->|FEATURE depends on SETTING| Post
    Post -->|if two-step on| F6[Content Pending Approval queue]
    Post -->|FEATURE triggers NOTIFICATION| F7[Notifications: General Posts]
    F7 -->|depends on| F8[Emails: ESP connected?]
    F9[Settings: Content visibility] -->|FEATURE depends on SETTING| Post
    Post -->|FEATURE affects USER| F10[Restrictions: peer visibility between roles]
    Post -->|FEATURE moderated by ADMIN| F11[Reported Content / Automated Moderation]

    classDef gate fill:#F0AD4E,stroke:#A87A2C,color:#000
    classDef core fill:#5B8DEF,stroke:#3A64B0,color:#fff
    class Post core
    class F1,F2,F3,F4,F5,F9 gate
```

This diagram is the visual counterpart of `../../CLAUDE.md`'s "Feature Documentation Workflow" — every future feature (e.g., Login, Sign Up, Social Login, or any of Feed's 7 already-documented functionalities) should be traceable through a chain like this before being considered fully documented.

## 11. Community Management → Settings — Deep Dive *(added 2026-08-25, VERIFIED via live QA)*

Full field-by-field analysis behind these diagrams: [`../modules/community-management-settings.md`](../modules/community-management-settings.md). Following the §10 convention, these diagrams use descriptive node labels rather than formal `entity:x` IDs (that ID scheme is reserved for the Login/Sign Up/Social Login/Feed entity-relationship track — see `../../CLAUDE.md` §Documentation Rules).

### 11.1 The five Settings-screen controls and their downstream reach

```mermaid
graph TD
    CommunitySettings[Community Management: Settings]
    CommunitySettings --> Discovery["Who can discover this community?"]
    CommunitySettings --> ContentVis["Who can view the content?"]
    CommunitySettings --> JoinProcess["What is the process to join?"]
    CommunitySettings --> EmailCollect["Collect Emails from Unverified/Logged-out Users?"]
    CommunitySettings --> MenuVis["Who can view the vertical menu?"]

    Discovery -->|SETTING controls MODULE| Explore[Explore: platform search/discovery]
    ContentVis -->|SETTING controls MODULE, blanket toggle| AllContent[All Feature-registry content modules]
    ContentVis -->|SETTING controls MODULE| LandingPage[Landing Page / Lock Screen]
    JoinProcess -->|SETTING controls MODULE| JoinRequests[Applications / Join Requests]
    JoinProcess -->|Open Joining only| RoleScope[Roles: which roles offered at signup]
    EmailCollect -->|SETTING controls MODULE, INFERRED| Subscriber[Subscriber]
    Subscriber -->|INFERRED| Newsletter[Newsletter]
    MenuVis -->|SETTING controls MODULE| SpacesNav[Spaces / left-nav rendering]

    classDef setting fill:#5B8DEF,stroke:#3A64B0,color:#fff
    classDef inferred fill:#F0AD4E,stroke:#A87A2C,color:#000
    class Discovery,ContentVis,JoinProcess,EmailCollect,MenuVis setting
    class Subscriber,Newsletter inferred
```

### 11.2 Join Process — two independent paths into Join Requests (CONFLICT DETECTED, see deep-dive file §4)

```mermaid
graph TD
    User[Prospective member]
    User --> Choice{Joining with a Membership Plan?}
    Choice -->|No — general join| GeneralGate["Join Process setting: Open Joining vs. Approval Required"]
    GeneralGate -->|Open Joining| Immediate[Immediate membership]
    GeneralGate -->|Approval Required| JoinRequests[Applications / Join Requests queue]
    Choice -->|Yes — plan selected| PlanGate[Membership Plan join request]
    PlanGate -->|VERIFIED 2026-08-25: routes here regardless of Join Process setting| JoinRequests
    JoinRequests --> AdminDecision[Admin Decision]
    AdminDecision --> Member[Community Member]
    Immediate --> Member

    classDef verified fill:#5CB85C,stroke:#3D8B3D,color:#fff
    classDef conflict fill:#D9534F,stroke:#A83A37,color:#fff
    class PlanGate,JoinRequests conflict
    class GeneralGate verified
```

### 11.3 Identity Verification → Billing fee mechanism

```mermaid
graph TD
    IDToggle["Identity Verification: master toggle (On)"] --> FeeChoice{Who pays the $1.50 fee?}
    FeeChoice -->|Charge Me| CommunityBill[Community's platform Billing invoice]
    FeeChoice -->|Charge the Users| MemberSignup[Charged to member at signup]
    IDToggle --> Checks["Checks: Age Restriction / Country Restriction"]
    Checks -->|even if user fails the check| CommunityBill
    CommunityBill -->|"VERIFIED example: $170 Professional Plan + 12 users x $1.50 = $188"| Billing[Platform Billing]

    classDef verified fill:#5CB85C,stroke:#3D8B3D,color:#fff
    class IDToggle,CommunityBill,Billing verified
```

## 12. Community Management → Permissions — Deep Dive *(added 2026-08-25, VERIFIED via live QA)*

Full analysis behind these diagrams: [`../modules/community-management-permissions.md`](../modules/community-management-permissions.md). Following the §10/§11 convention, these diagrams use descriptive node labels rather than formal `entity:x` IDs.

### 12.1 The Permission Model hierarchy (general, reusable for every future module)

```mermaid
graph TD
    CommunitySetting[Community Setting] --> Feature{Feature: Enabled?}
    Feature -->|Disabled| NoAccess[Module absent — no further evaluation]
    Feature -->|Enabled| Role[Role assigned to user]
    Role --> Permission[Permission / Privilege granted to Role]
    Permission --> Restriction{Restriction blocks this target?}
    Restriction -->|Yes, hypothesis - TO BE CONFIRMED| Blocked[Action blocked for that target]
    Restriction -->|No| UserAccess[User Access]
    UserAccess --> FeatureAction[Feature Action attempted]
    FeatureAction --> Result[Result: Allowed / Denied / Pending Approval]

    classDef unconfirmed fill:#F0AD4E,stroke:#A87A2C,color:#000
    class Restriction,Blocked unconfirmed
```

### 12.2 Two permission surfaces gating the same features (Feed example)

```mermaid
graph TD
    AdminPerm["ADMIN-PERM-01: Who can post content? (Community Management -> Permissions)"]
    Privilege["PERM-FEED-02: Post (Roles & Permissions -> Set Permissions)"]
    AdminPerm -.->|NEEDS CONFIRMATION: precedence undefined, CM-PERM-001| Privilege
    AdminPerm --> Feed[Feed: Create Post action]
    Privilege --> Feed

    TwoStep["ADMIN-PERM-02: Enable Two Step Posting"] --> Feed
    Feed -->|Two-Step On, bypass unchecked| Pending[Content Pending Approval queue]
    Feed -->|Two-Step Off, or bypass checked - PERM-APPROVAL-01| Published[Post published to Feed]
    Bypass["PERM-APPROVAL-01: post without approval (Viewer: CHECKED)"] -.->|moot - Viewer's PERM-FEED-02 is UNCHECKED, CM-PERM-002| Feed

    classDef needsconf fill:#F0AD4E,stroke:#A87A2C,color:#000
    classDef verified fill:#5CB85C,stroke:#3D8B3D,color:#fff
    class AdminPerm,Privilege,Bypass needsconf
    class TwoStep verified
```

### 12.3 Role → Permission → Restriction → User Access → Notification chain

```mermaid
graph TD
    Role[Role: e.g. Alumni] --> Permission["Permission: PERM-DIRECTOR-01 View, PERM-MSG-01 Send/Receive"]
    Permission --> UserAccessGeneral[General User Access granted]
    RestrictionRole[Restriction configured: Alumni -> Students] --> Restriction["REST-03: Cannot Send Messages to"]
    Restriction -.->|hypothesis: overrides for that target only, CM-PERM-007| UserAccessGeneral
    UserAccessGeneral --> FeatureAction[Feature Action: send message / view profile]
    FeatureAction --> Notification{Notification fires?}
    Notification -->|UNKNOWN - not tested| RecipientCheck["Recipient scope: All Members / By Role / Only Super Admin"]

    classDef unconfirmed fill:#F0AD4E,stroke:#A87A2C,color:#000
    class Restriction,Notification,RecipientCheck unconfirmed
```

### 12.4 Permission → UI Impact — three possible states

```mermaid
graph TD
    PermCheck{Role holds this Permission?}
    PermCheck -->|No, Feature-level| Hidden["Hidden UI - CONFIRMED at Feature level, BR-001"]
    PermCheck -->|No, single-Privilege-level| HiddenOrDisabled["Hidden UI OR Visible-but-disabled - NOT DISAMBIGUATED"]
    PermCheck -->|No, screen-level direct access| Denied["Visible-but-access-denied - UNKNOWN, not tested"]
    PermCheck -->|Yes| Allowed[Action available]

    classDef unconfirmed fill:#F0AD4E,stroke:#A87A2C,color:#000
    class HiddenOrDisabled,Denied unconfirmed
```

---

## 13. Community Management → Notifications — Deep Dive *(added 2026-08-25, VERIFIED via live QA)*

Full analysis behind these diagrams: [`../modules/community-management-notifications.md`](../modules/community-management-notifications.md). Per-event IDs: [`notification-event-catalog.md`](notification-event-catalog.md). Following the §10/§11/§12 convention, these diagrams use descriptive node labels rather than formal `entity:x` IDs.

### 13.1 Generic notification flow (per the brief's own example graph)

```mermaid
graph TD
    Feature --> Event
    Event --> NotificationRule
    NotificationRule --> Recipient
    NotificationRule --> Email
    NotificationRule --> InApp
    UserPreference --> NotificationRule
    CommunitySetting --> NotificationRule
    Permission --> NotificationEligibility
    NotificationEligibility --> Recipient

    classDef unconfirmed fill:#F0AD4E,stroke:#A87A2C,color:#000
    class UserPreference,Permission,NotificationEligibility unconfirmed
```

### 13.2 Post Created — live evidence flow

```mermaid
graph TD
    User[User publishes a Feed post] --> Event["NOTIF-FEED-001: Post Created"]
    Event --> Gate1{Feed Feature enabled?}
    Gate1 -->|Yes| Gate2{"General Posts trigger On? (Notifications screen)"}
    Gate2 -->|Yes, VERIFIED live| Gate3{"Who receives notifications scope"}
    Gate3 -->|All Community Members, observed| Gate4{"User's own Community Notifications relevance tier - unconfirmed interaction"}
    Gate4 --> Delivered["In-App entry in /notification - OBSERVED live: reached Admin for others' posts"]
    Gate4 --> EmailSent["Email - checkbox confirmed on, delivery not independently verified"]

    classDef verified fill:#5CB85C,stroke:#3D8B3D,color:#fff
    classDef unconfirmed fill:#F0AD4E,stroke:#A87A2C,color:#000
    class Gate1,Gate2,Gate3,Delivered verified
    class Gate4,EmailSent unconfirmed
```

### 13.3 Recipient architecture — categories actually evidenced

```mermaid
graph TD
    Trigger1["General Posts / Events"] --> RecipientRule1["Who receives notifications scope"]
    RecipientRule1 --> CommunityMember["Community Member - CONFIRMED"]
    CommunityMember --> Channel1["In-App + Email"]

    Trigger2["Join Request Submitted"] --> RecipientRule2["Applications privilege holder"]
    RecipientRule2 --> Admin["Community Admin - CONFIRMED"]
    Admin --> Channel2["In-App"]

    Trigger3["Invitation Accepted"] --> RecipientRule3["Inviter / Admin"]
    RecipientRule3 --> Admin

    Trigger4["Community Invitation Sent"] --> RecipientRule4["The invited individual"]
    RecipientRule4 --> InvitedUser["Invited User - even pre-membership"]
    InvitedUser --> Channel2

    Trigger5["Profile Visited"] --> RecipientRule5["The profile owner"]
    RecipientRule5 --> ProfileOwner["Profile Owner - CONFIRMED"]
    ProfileOwner --> Channel2

    Trigger6["Like / Comment / Share"] --> RecipientRuleUnknown["No recipient rule observed"]
    RecipientRuleUnknown --> Unknown["UNKNOWN - negative finding"]

    classDef verified fill:#5CB85C,stroke:#3D8B3D,color:#fff
    classDef unconfirmed fill:#F0AD4E,stroke:#A87A2C,color:#000
    class CommunityMember,Admin,InvitedUser,ProfileOwner verified
    class Unknown unconfirmed
```

### 13.4 Permission / Restriction → Notification eligibility (conceptual, unresolved)

```mermaid
graph TD
    Permission["Role holds View/Interact Permission?"] --> NotificationEligibility{Notification Eligible?}
    Restriction["Restriction blocks this recipient?"] --> NotificationEligibility
    NotificationEligibility -->|hypothesis, NOT CONFIRMED| Recipient[Recipient receives notification]
    NotificationEligibility -->|hypothesis, NOT CONFIRMED| Suppressed[Notification suppressed or undeliverable]

    UserPreference["User's Community Notifications relevance tier"] --> FinalDelivery{Final Delivery?}
    Recipient --> FinalDelivery
    FinalDelivery -->|unconfirmed composition, CM-NOTIF-002| Delivered[Delivered to user]

    classDef unconfirmed fill:#F0AD4E,stroke:#A87A2C,color:#000
    class NotificationEligibility,Recipient,Suppressed,FinalDelivery,Delivered unconfirmed
```

---

## 14. Community Management → Feature Settings — Deep Dive *(added 2026-08-25, VERIFIED via live QA)*

Full analysis behind these diagrams: [`../modules/community-management-features.md`](../modules/community-management-features.md). Per-feature dependency table: [`feature-dependency-map.md`](feature-dependency-map.md). Following the §10–§13 convention, these diagrams use descriptive node labels rather than formal `entity:x` IDs.

### 14.1 Generic Feature Settings dependency chain (per the brief's own example graph)

```mermaid
graph TD
    CommunitySetting --> FeatureSetting
    FeatureSetting --> Feature
    Feature --> Role
    Role --> Permission
    Permission --> Feature
    Feature --> Restriction
    Feature --> Notification
    Feature --> UserAccess
    FeatureSetting --> Navigation

    classDef verified fill:#5CB85C,stroke:#3D8B3D,color:#fff
    class CommunitySetting,FeatureSetting,Feature,Role,Permission verified
```

### 14.2 Feed-specific dependency architecture (matches `community-management-features.md` §18 — architecture only, not the detailed Create Post feature)

```mermaid
graph TD
    FeedFeature["Feed Feature Setting - Enabled, VERIFIED"] --> FeedVisibility["Feed Visibility - Content Visibility Community Setting"]
    FeedVisibility --> Role["Role - Admin/Moderator/Contributor/Viewer/custom"]
    Role --> FeedPerms["Feed Permissions - PERM-FEED-01..06"]
    FeedPerms --> Restrictions["User Restrictions - none found targeting Feed directly"]
    Restrictions --> CreatePost["Create Post - PERM-FEED-02, gate only"]
    CreatePost --> PostType["Post Type - not investigated this pass"]
    PostType --> ContentApproval["Content Approval - PERM-APPROVAL-01/02 + Two-Step Posting toggle"]
    ContentApproval --> PostVisibility["Post Visibility - not investigated beyond Content Visibility"]
    PostVisibility --> Engagement["Like/Comment/Share/View - PERM-FEED-03/04/05/01"]
    Engagement --> Notifications["Notifications - General Posts trigger, VERIFIED fires"]
    Notifications --> Moderation["Moderation - Report Content, PERM-REPORT-01/02/03"]

    classDef verified fill:#5CB85C,stroke:#3D8B3D,color:#fff
    classDef unconfirmed fill:#F0AD4E,stroke:#A87A2C,color:#000
    class FeedFeature,FeedVisibility,Role,FeedPerms,CreatePost,ContentApproval,Notifications,Moderation verified
    class Restrictions,PostType,PostVisibility,Engagement unconfirmed
```

### 14.3 Content Approval Feature-vs-Permission finding (CM-FEATURE-001)

```mermaid
graph TD
    ContentApprovalFeature["Content Approval Feature Setting - ON, VERIFIED"] --> Apparatus["Content Approval apparatus exists - PERM-APPROVAL-01/02 configurable, Content Pending Approval screen reachable"]
    TwoStepToggle["Enable Two Step Posting - ADMIN-PERM-02, Permissions screen - OFF, VERIFIED every pass to date"] --> Enforcement{Is a new post actually routed through approval?}
    Apparatus --> Enforcement
    Enforcement -->|"NO - apparatus exists but is not enforced"| Result["Neither layer overrides the other - they answer different questions"]

    classDef verified fill:#5CB85C,stroke:#3D8B3D,color:#fff
    class ContentApprovalFeature,TwoStepToggle,Apparatus,Result verified
```

### 14.4 Per-Space override mechanism — first concrete instance (CM-FEATURE-003)

Every "Global Setting" banner on the Settings, Permissions, Notifications, and Features screens (§10.2, `module-dependency-map.md` row 51) has said since the very first Community Management pass that "Spaces can still be customized," with no located mechanism — until this pass found one, for exactly one setting.

```mermaid
graph TD
    GlobalBanner["Global Setting banner - Settings / Permissions / Notifications / Features screens"] -.->|mechanism unlocated for these three screens, TO BE CONFIRMED| SpaceOverride["Per-Space override mechanism"]
    FeatureRename["Feature Rename modal - Features screen, Popular Features only"] --> Checkbox["Checkbox: The changes will apply to all spaces"]
    Checkbox -->|VERIFIED 2026-08-25: first concrete mechanism found, this setting only| SpaceOverride
    SpaceOverride -.->|generalization to Settings/Permissions/Notifications UNCONFIRMED| GlobalBanner

    classDef verified fill:#5CB85C,stroke:#3D8B3D,color:#fff
    classDef unconfirmed fill:#F0AD4E,stroke:#A87A2C,color:#000
    class FeatureRename,Checkbox verified
    class GlobalBanner,SpaceOverride unconfirmed
```

---

## Changelog

- 2026-08-25 — **Review pass (no new live QA).** Read every file in the project end to end and reconciled this file and `../../CLAUDE.md` against the four Community Management deep-dive files. Fixed a stale "Last updated: 2026-08-24" header line (this file had in fact been updated three more times since, adding §§11–13 and now §14, without the header being bumped) and extended the MERGE NOTE's source-file list to name the later companion files (`notification-event-catalog.md`, `notification-dependency-map.md`, `feature-dependency-map.md`) and the four per-area deep-dive files. Added §14.4, a new diagram visualizing the per-Space override checkbox found for feature renaming (`CM-FEATURE-003`) against the still-open general "Global Setting" question — this relationship existed in `community-management-features.md` §14 and `module-dependency-map.md` but had not previously been given a graph entry of its own. No existing entity in Sections 1–14 was altered, retagged, or promoted from INFERRED to VERIFIED.
- 2026-08-25 — **Added Section 14: Community Management → Feature Settings deep dive.** Live QA analysis of the Features module (full detail in `../modules/community-management-features.md`, dependency table in `feature-dependency-map.md`). Key new findings visualized: (1) the generic CommunitySetting→FeatureSetting→Feature→Role→Permission→Restriction/Notification/UserAccess/Navigation chain, per the brief's own example graph; (2) a Feed-specific dependency-architecture-only graph (matching §18 of the module file, explicitly not the detailed Create Post feature); (3) the Content Approval Feature-vs-Permission diagram illustrating CM-FEATURE-001 — the clearest confirmed example in this knowledge base of a Feature Setting and a Permission-screen enforcement toggle operating as independent, non-conflicting layers. New business rules `CM-FEATURE-001`–`007` added to `../modules/community-management-features.md` (not this file, per the no-duplication rule). No existing entity in Sections 1–13 was altered or retagged.
- 2026-08-25 — **Added Section 14: Community Management → Feature Settings deep dive.** Live QA analysis of the Features module (full detail in `../modules/community-management-features.md`, dependency table in `feature-dependency-map.md`). Key new findings visualized: (1) the generic CommunitySetting→FeatureSetting→Feature→Role→Permission→Restriction/Notification/UserAccess/Navigation chain, per the brief's own example graph; (2) a Feed-specific dependency-architecture-only graph (matching §18 of the module file, explicitly not the detailed Create Post feature); (3) the Content Approval Feature-vs-Permission diagram illustrating CM-FEATURE-001 — the clearest confirmed example in this knowledge base of a Feature Setting and a Permission-screen enforcement toggle operating as independent, non-conflicting layers. New business rules `CM-FEATURE-001`–`007` added to `../modules/community-management-features.md` (not this file, per the no-duplication rule). No existing entity in Sections 1–13 was altered or retagged.
- 2026-08-25 — **Added Section 13: Community Management → Notifications deep dive.** Live QA analysis of the Notifications module (full detail in `../modules/community-management-notifications.md`, event catalog in `notification-event-catalog.md`, dependency table in `notification-dependency-map.md`). Key new findings visualized: (1) the generic Feature→Event→NotificationRule→Recipient/Channel flow, per the requested example graph; (2) a live-evidence Post-Created flow showing which gates were actually confirmed (Feature, trigger toggle, recipient scope) versus which remain conceptual (user preference interaction, email delivery confirmation); (3) the recipient-category graph distinguishing CONFIRMED categories (Community Member, Admin, Invited User, Profile Owner) from the Like/Comment/Share negative finding; (4) the Permission/Restriction→Notification-eligibility diagram, explicitly marked unconfirmed throughout since no live test exercised these interactions. New business rules `CM-NOTIF-001`–`007` added to `../modules/community-management-notifications.md` (not this file, per the no-duplication rule). No existing entity in Sections 1–12 was altered or retagged.
- 2026-08-25 — **Added Section 12: Community Management → Permissions deep dive.** Live QA analysis of the Permissions module (full detail in `../modules/community-management-permissions.md`). Key new findings visualized: (1) the generalized, reusable Permission Model hierarchy (Community Setting → Feature → Role → Permission → Restriction → User Access → Feature Action → Result); (2) the two-permission-surface double-gate pattern affecting Feed, Spaces, Media Center, and Content Moderation (Community-Administration `ADMIN-PERM-NN` vs. Privileges-matrix `PERM-<GROUP>-NN`), flagged NEEDS CONFIRMATION for precedence; (3) the Content-Approval/Feed-Post checkbox-independence finding (Viewer role); (4) the Permission-vs-Restriction precedence hypothesis, explicitly marked unconfirmed; (5) the three-way Permission→UI-Impact model (Hidden/Disabled/Denied), with the granular (non-Feature-level) case flagged as the top open verification gap. New business rules `CM-PERM-001`–`007` added to `../modules/community-management-permissions.md` (not this file, per the no-duplication rule). No existing entity in Sections 1–11 was altered or retagged.
- 2026-08-25 — **Added Section 11: Community Management → Settings deep dive.** Live QA analysis of the `Community Management → Settings` screen's five controls (full detail in `../modules/community-management-settings.md`). Key new findings: (1) a CONFLICT DETECTED — a Membership Plan join request populates the Applications/Join Requests queue independent of the general Join Process setting, contradicting the prior assumption in `community-management-rules.md` BR-011; (2) resolved a prior TO BE CONFIRMED item — "Who receives notifications?" has three options (All Community Members, By User Role, Only Super Admin), not just one; (3) a concrete, numerically-worked Identity Verification → Billing fee mechanism ($1.50/user, stacks on plan price, charged even on failed verification); (4) Content Visibility confirmed to be a single blanket toggle rather than a per-module setting; (5) the Join-Process role-scope multi-select (Open Joining only) as a new Settings → Roles dependency. No existing entity in Sections 1–10 was altered or retagged — all additions are new content in Section 11 plus cross-referencing updates in `settings-dependency-map.md`, `module-dependency-map.md`, and `community-management-rules.md`.
- 2026-08-25 — **Merged with the Community Management architecture track.** Updated `module:community-management` from UNDOCUMENTED to DOCUMENTED (full detail: `../modules/community-management.md`, `module-dependency-map.md`, `settings-dependency-map.md`, `roles-permissions-map.md`, `notification-architecture.md`); confirmed item-for-item that Feed's referenced Roles & Permissions items ("View Feed," "Add Likes," "Add/View Comments," "Share," "Filter") match the live Set Permissions matrix; added a NEEDS-CONFIRMATION-flagged reading of `conflict:community-vs-community-management` (community = tenant instance, community-management = its admin console — not confirmed with product owner); confirmed five live roles (Owner, Admin, Moderator, Contributor, Viewer) exist, partially addressing the long-open "no named community-wide roles confirmed" gap in Section 3 (mapping to Feed's four role labels remains NEEDS CONFIRMATION); added Section 10 (visual Mermaid diagrams). No existing VERIFIED/USER_PROVIDED/INFERRED content from the Login/Sign Up/Social Login/Feed track was altered, removed, or retagged. Also: this session accidentally overwrote the project's original `CLAUDE.md` before discovering this file and the `modules/*.md` records already existed — see the reconstructed `../../CLAUDE.md`'s own header note. This `knowledge-graph.md` file was not affected by that incident.
- 2026-08-24 — Added `module:feed`'s seventh documented functionality (Feed Search and Filter: Keyword Search + Category Filters) to the graph: new entity `screen:feed-search-filter`; new business rules `rule:feed-filter-category-list`, `rule:feed-keyword-search`; new module `module:follow` (undocumented — implied solely by the "Following" filter category, with no other trace in the project); new relationship edges mapping most of the 15 filter categories to concepts already documented under Functionalities #1, #4, and #5; and two new conflicts — `conflict:feed-kudos-filter-missing` ("Kudos," a named Ask-and-Offer-Help subtype, is absent from the filter list) and `conflict:feed-following-undocumented` (the "Following" category implies an undocumented follow/subscribe feature). Built strictly from facts in the user's functionality description — no assumptions about typical search/filter behavior were added. No cross-file updates to Login, Sign Up, or Social Login this turn (no entry-point/auth-flow implication was described).
- 2026-08-24 — Updated (not duplicated) the graph entries for `rule:feed-discover-members-only` and `rule:feed-community-visibility-gates-content` / `screen:community-setting` with confirmed setting names and option values from a follow-up description of the same View Post functionality: "Who can discover this community" and "Who Can view the Community," both offering Internet Users or Only Community Members. Added two `possibly_same_as` relationship rows flagging these as very likely — but not explicitly confirmed — restatements of the previously-documented settings. "Internet Users" is newly confirmed as the non-restrictive option for both. No new functionality or module entity created.
- 2026-08-24 — Added `module:feed`'s sixth documented functionality (Feed Engagement Permissions and Notifications: Like, Comment, Reply, Collaborate, Share, Filter) to the graph: new business rules `rule:feed-admin-permission-exempt`, `rule:feed-like-notifies-post-admin`, `rule:feed-comment-notifies-post-admin`, `rule:feed-reply-notifies-commenter`, `rule:feed-tag-notifies-tagged-user` — the first concretely confirmed Feed notification triggers in this project; four new permissions added to `module:community-management`'s description (Add Likes, Add/View Comments, Share, Filter); and two new conflicts — `conflict:feed-collaborate-vs-sharing` (possible duplicate of Functionality #4's multi-destination sharing) and `conflict:feed-notification-channel-gap` (Badge notifications not mentioned alongside Email/in-app). Built strictly from facts in the user's functionality description — no assumptions added.
- 2026-08-24 — Added `module:feed`'s fifth documented functionality (Post Actions Menu: Edit, Copy Link, Save, Pin, Delete, Pin to Media Centre, Report Post) to the graph: new entities `module:media-centre`, `screen:post-actions-menu`; new business rules `rule:feed-post-menu-scope`, `rule:feed-share-link-cross-state`; new relationship edges confirming `module:login`/`module:signup` gain a clarified alternate entry point (a shared post link with inline Sign Up/Login) and `module:feed` depends on `module:media-centre`; and a new conflict `conflict:feed-share-link-bypasses-visibility` (unclear whether a copied link bypasses Discover's members-only scope). Cross-referenced directly in `modules/login-module.md` and `modules/signup-module.md`. Built strictly from facts in the user's functionality description — no assumptions added.
- 2026-08-24 — Added `module:feed`'s fourth documented functionality (Edit Post, Delete Post, and Multi-Community/Space Post Sharing) to the graph: new role entities `role:community-admin`, `role:admin-user-role`, `role:community-owner`, `role:post-admin`; new business rules `rule:feed-multi-destination-sharing`, `rule:feed-discover-toggle-editable`, `rule:feed-edit-own-post-only`, `rule:feed-delete-role-hierarchy`; new conflicts `conflict:feed-role-terminology` (four unreconciled role labels) and `conflict:feed-edit-delete-asymmetry` (Delete granted to Admin/Owner for others' posts, Edit is not); and a new relationship confirming `module:login`/`module:social-login` users can belong to multiple communities, partially narrowing (not closing) each module's own open "multiple communities" question — cross-referenced directly in `modules/login-module.md` and `modules/social-login-module.md`. Built strictly from facts in the user's functionality description — no assumptions added.
- 2026-08-24 — Added `module:feed`'s third documented functionality (Rename and Remove Feed / Header Feature Management) to the graph: new entities `module:space`, `entity:top-header-navigation`, `screen:add-remove-feature`, `screen:top-header`; new business rules `rule:feed-admin-only-restore`, `rule:feed-rename-scope-checkbox`; new relationship edges from `module:feed` to `module:space` and `entity:top-header-navigation`; and two new conflicts — `conflict:feed-header-permission-gap` (no stated permission gate for the general-user Rename/Remove action, unlike Create Post/View Post) and `conflict:feed-header-scope-ambiguity` (whether this mechanism is Feed-specific or shared by other header features, given the generically-named Admin control). Built strictly from facts in the user's Rename/Remove functionality description — no assumptions added.
- 2026-08-24 — Added `module:feed`'s second documented functionality (View Post / Feed Visibility) to the graph: new entities `screen:set-permission`, `screen:community-setting`; new business rules `rule:feed-view-feed-checkbox`, `rule:feed-community-visibility-gates-content`, `rule:feed-discover-members-only`; new relationship edges (Feed's viewing dependency on its own Create Post functionality; Discover configured by Community Management); expanded `module:community-management` and `module:discover` descriptions; and a new conflict `conflict:feed-visibility-precedence` (the three/four layered visibility rules have no stated combination/precedence logic). Built strictly from facts in the user's View Post functionality description — no assumptions added.
- 2026-08-24 — Added `module:feed`'s first documented functionality (Create Post) to the graph: new entities `screen:login-page`, `screen:feed`, `screen:create-post-popup`, `screen:post-options-popup`, `module:community-management`, `module:discover`, `service:ai-content-assist`; new business rules `rule:feed-*` (6); new relationship edges from `module:feed` to its dependencies; and two new conflicts — `conflict:login-url-mismatch` (Feed's reference login link vs. the Login module's documented entry point) and `conflict:community-vs-community-management` (whether "Community" and "Community Management" are the same entity). All entities/relationships built strictly from facts in the user's Feed functionality description — no assumptions about typical feed behavior were added.
- 2026-08-24 — File created (did not previously exist in the project folder despite being referenced in `CLAUDE.md`). Reconstructed entities and relationships entirely from confirmed facts already present in `modules/login-module.md`, `modules/signup-module.md`, and `modules/social-login-module.md` — no new facts invented. Registered `module:feed` with no relationships, since no functionality details have been provided for it yet. Carried forward the 6 known conflicts already listed in `CLAUDE.md`'s "Known Critical Constraints" as stable `conflict:x` entities.
