# Settings Dependency Map

**Parent:** [`../README.md`](../README.md) · **Referenced by:** [`CLAUDE.md`](../../CLAUDE.md), [`../modules/community-management.md`](../modules/community-management.md)

This document answers "which setting affects which module," organized by settings **group** rather than by module (the inverse view — module-to-module — lives in `module-dependency-map.md`). Detailed field-by-field screen contents live in `../modules/community-management.md`; this file exists to trace a setting outward to everything it touches.

**Classification key:** CONFIRMED · OBSERVED · INFERRED · UNKNOWN · TO BE CONFIRMED (see `CLAUDE.md` §Known Unknowns for definitions).

---

## 1. Community Settings (`Community Management → Settings`)

Applies community-wide by default; Spaces "can still be customized" per the in-app Global Setting banner (TO BE CONFIRMED as to the exact per-Space mechanism — see `module-dependency-map.md` Open Items).

**2026-08-25 deep-dive update:** a full field-by-field analysis of this screen (all 5 settings, every option's exact copy, per-setting cross-module reach, a CONFLICT DETECTED finding, and a QA impact matrix) now lives in [`../modules/community-management-settings.md`](../modules/community-management-settings.md). The table below is kept as the quick-reference summary; do not duplicate the full analysis here.

| Setting | Options | Modules Affected | Status |
|---|---|---|---|
| Community visibility (discoverability) | Internet Users \| Only Community Members | Explore (platform-level search/discovery of the community) | OBSERVED |
| Content visibility | Internet Users \| Only Community Members | Blanket toggle covering all community content, not a per-module setting (VERIFIED 2026-08-25 from the setting's own "content shared within your community" wording) — see deep-dive file for the per-module NEEDS CONFIRMATION table | OBSERVED (mechanism) |
| Join process | Open Joining (with an optional role-scope multi-select, "Only selected roles will be shown to new users") \| Approval Required | Applications/Join Requests — **not gated by this setting alone**: a Membership Plan join request populates the Join Requests queue independent of Open Joining vs. Approval Required (CONFLICT DETECTED, see deep-dive file §4); Landing Page/Lock Screen; Roles (role-scope field, Open Joining only) | OBSERVED / VERIFIED 2026-08-25 (conflict) |
| Email collection (from unverified/logged-out users) | Force Collect \| Add Subscribe Button \| Off | Landing Page/Lock Screen; indirectly, Subscriber (a "subscribe" click here can create a Subscriber record) | OBSERVED (toggle) / INFERRED (Subscriber linkage) |
| Vertical menu visibility | Internet Users \| Only Community Members | Left navigation / Spaces list visibility to non-members. VERIFIED 2026-08-25 to be independently configurable from both settings above — this live community has Discovery = Internet Users, Content = Internet Users, but Vertical Menu = Only Community Members simultaneously | OBSERVED |

---

## 2. Feature Settings (`Community Management → Features`)

**2026-08-25 deep-dive update:** a full 24-section functional/architectural analysis of this screen (the exact 32-feature inventory across 4 groups, the six-layer Community Setting/Feature Setting/Role/Permission/Restriction/Notification-Setting distinction, the rename mechanism, and cross-module dependency chains) now lives in [`../modules/community-management-features.md`](../modules/community-management-features.md), with a companion dependency table in [`feature-dependency-map.md`](feature-dependency-map.md). The table below is kept as the quick-reference summary; do not duplicate the full analysis here.

| Setting | Options | Modules Affected | Status |
|---|---|---|---|
| Enable/Disable (per feature) | On \| Off | The named module/feature's presence in navigation, Feed composer, and eligibility to appear in the Roles & Permissions Privileges matrix. **VERIFIED 2026-08-25: all 32 features observed Enabled live** — no disabled feature existed to observe passively; the disabled-state half of this row remains TO BE CONFIRMED for every feature | OBSERVED (enabled state) / TO BE CONFIRMED (disabled state) |
| Rename Feature | Free text, Popular Features group only (VERIFIED 2026-08-25: no rename control exists on Community/Moderation/Invitation Features cards, CM-FEATURE-004) | Display label of the feature throughout the community's UI (nav, composer) — **VERIFIED 2026-08-25: confirmed UI-label/sidebar-scoped only** via the rename modal's exact text ("This change will apply only sidebar"), not a business-entity or URL/route rename (CM-FEATURE-002) | VERIFIED 2026-08-25 |
| Rename Feature — per-Space override | Checkbox: "The changes will apply to all spaces" | Spaces — **VERIFIED 2026-08-25: this is the first directly-confirmed, concrete mechanism for the long-referenced per-Space override pattern** (see §1 above and `module-dependency-map.md` row 51); confirmed for this specific setting only, not yet shown to generalize (CM-FEATURE-003) | VERIFIED 2026-08-25 (this case) / TO BE CONFIRMED (general case) |

Full feature registry (Popular / Community / Moderation / Invitation groups) is listed in `../modules/community-management.md` §5 and, with full per-feature attribute detail, in `../modules/community-management-features.md` §2.

---

## 3. Permission Settings

Two distinct permission surfaces exist — do not conflate them (see `roles-permissions-map.md` §1 for the structural explanation):

| Setting Surface | Grants | Scope | Modules Affected | Status |
|---|---|---|---|---|
| Community Management → Permissions | A fixed list of ~12 cross-cutting admin capabilities, each "By User Role" | Community-wide | Feed (posting), Media Center, Spaces, Huddle/Webinar, Invitations, Community Profile, Content Moderation, User Management, Community Settings access, Roles & Permissions access | OBSERVED |
| Roles & Permissions → Set Permissions (Privileges) | ~78+ per-feature actions, each assignable per role | Community-wide (Space override TO BE CONFIRMED) | Every Feature-registry module — full list in `roles-permissions-map.md` §3 | OBSERVED |
| Roles & Permissions → Set Restrictions | Peer-to-peer visibility blocks between two roles | Community-wide (Space override TO BE CONFIRMED) | Profile, Resume, In-App Messaging, App Store/Calendly, Email, Phone visibility — full list in `roles-permissions-map.md` §4 | OBSERVED |

Resulting user access = intersection of: Community Management → Permissions (if applicable to the action) **AND** Roles & Permissions → Set Permissions (the specific Privilege) **AND NOT** blocked by Roles & Permissions → Set Restrictions (if the action targets another user).

---

## 4. Customization Settings (`Community Management → Customizations`)

| Setting | Options | Modules Affected | Status |
|---|---|---|---|
| Default Landing Page — Web (Member) | Any enabled module (e.g., Wellness Feed) | Determines first screen a logged-in member sees on web | OBSERVED |
| Default Landing Page — Web (Non-Member) | Any enabled module or Lock Screen | Determines first screen a non-member sees on web; **overridden** to Lock Screen automatically if the community is Private, regardless of this setting | OBSERVED |
| Default Landing Page — Mobile (Member) | Any enabled module | Same as Web, mobile app context | OBSERVED |
| Default Landing Page — Mobile (Non-Member) | Any enabled module or Lock Screen | Same override rule as Web | OBSERVED |
| Directory — Default Sort | e.g., Recently Added | Directory initial sort order | OBSERVED |
| Directory — Default View | e.g., Expanded | Directory initial layout | OBSERVED |
| Media Center — Default View | e.g., Grid View | Media Center initial layout | OBSERVED |
| Profile Completion (force on join) | On \| Off | User Profile — whether a new member is forced to complete their profile before navigating the community | OBSERVED |
| Community Welcome Email (send on join) | On \| Off | Delivery counterpart to Features → "Community Welcome Message" | OBSERVED |
| Community Guidelines Email (send on join) | On \| Off | Delivery counterpart to Features → "Community Guidelines and Expectations" | OBSERVED |

---

## 5. Branding & Domain Settings

| Setting | Options | Modules Affected | Status |
|---|---|---|---|
| Community Color / Advanced Branding theme | Custom hex, preset swatches, theme customizer | Community Profile, Landing Page, overall UI chrome | OBSERVED |
| Domain — Community URL prefix | Free text | Default community login/join link | OBSERVED |
| Domain — Custom Domain | Add a domain | Website Builder (unlocks); Social Login options for that domain (unlocks, per business input) | OBSERVED (Website gate) / TO BE CONFIRMED (social login) |
| Landing Page (Lock Screen) design | Header/Body/Footer content blocks, Remove Lock Screen toggle | What a gated non-member sees; triggering condition comes from Community Settings (§1), not from this screen itself | OBSERVED |

---

## 6. Monetization Settings

| Setting | Options | Modules Affected | Status |
|---|---|---|---|
| Connect Stripe | Connected \| Not connected | Membership Plans (creation blocked until connected); Payment History (dashboard link only available once connected) | OBSERVED |
| Membership Plans | Admin-defined plans, each Published/Draft, each scopable to specific areas (e.g., Feed) | Applications (requests tagged by plan); Community Profile (plan cards) | OBSERVED |
| Identity Verification fee payer | Charge Me (community) \| Charge the Users (member) | Billing (platform invoice line item) | OBSERVED |
| Identity Verification checks | Age Restriction \| Country Restriction | Community join flow | OBSERVED |
| Identity Verification fee amount | Flat **$1.50 per verified user**, stacked on top of the platform Billing plan price (VERIFIED 2026-08-25 via the screen's own worked "Checkout Summary" example: $170 Professional Plan + 12 users × $1.50 = $188 total) | Billing (platform layer) — concrete confirmed mechanism, not just a toggle | VERIFIED 2026-08-25 |
| Identity Verification fee on failed check | Fee is still charged even if the user fails the configured restriction and doesn't qualify (exact in-app note) | Billing (platform layer) | VERIFIED 2026-08-25 |

---

## 7. Notification Settings

**2026-08-25 deep-dive update:** a full 30-section functional/architectural analysis of this screen (all settings, the user-level Notification Preferences modal, per-event evidence, and cross-module relationships) now lives in [`../modules/community-management-notifications.md`](../modules/community-management-notifications.md), with companion files [`notification-event-catalog.md`](notification-event-catalog.md) and [`notification-dependency-map.md`](notification-dependency-map.md). Full trigger-level detail also lives in `notification-architecture.md`. The table below is kept as the quick-reference summary; do not duplicate the full analysis here.

| Setting | Options | Modules Affected | Status |
|---|---|---|---|
| Mute All Notifications | On \| Off | Suppresses all community-level notification output | OBSERVED |
| Who receives notifications | **All Community Members** (current value) \| **By User Role** ("Users based on their role receive notifications") \| **Only Super Admin** ("Only the Super Admin receives notifications") | Recipient scope for all triggers below | VERIFIED 2026-08-25 — all three options read directly from the live dropdown; previously marked TO BE CONFIRMED as to whether narrower scopes existed — resolved |
| Per-content-type In-App/Email toggles | On/Off per channel, per type (General Posts, Events, Career Opportunities, Companies and Services, Fundraising Initiatives, Polls and Survey, Ask and Offer Help) | Each respective Feature-registry module | OBSERVED |
| Email Digest frequency | **VERIFIED 2026-08-25 — 6 options:** Daily \| Every other day \| Twice a week \| Once a week (current) \| Twice a month \| Once a month | Batches email notifications instead of sending immediately | VERIFIED 2026-08-25 (supersedes the earlier partial 3-option listing) |
| Emails (ESP provider) | SendGrid \| Amazon SES \| Mailgun \| Postmark \| Mailchimp Transactional \| Custom SMTP | Delivery infrastructure underneath every "Email" toggle above | OBSERVED |
| Chat notifications | Per-user, not admin-configurable | Chat module only | OBSERVED (explicit exception) |
| User Notification Preferences (account menu, not this screen) | In-App: Community Notifications relevance (3 tiers) + Chat controls; Email: same relevance tiers + Chat Email On/Off; Trigger points: push conditions, mention words, reply-thread rules | Overlays/narrows every setting in this table for that individual user — precedence vs. the community-wide settings above is unconfirmed | VERIFIED 2026-08-25 (screen located and captured) / NEEDS CONFIRMATION (precedence) |

---

## 8. Profile Field Settings

| Setting | Options | Modules Affected | Status |
|---|---|---|---|
| Custom Fields | Text \| Single Select \| Multi Select (+ recommended templates) | Field Layouts (fields become placeable); Directory (fields become filterable if enabled) | OBSERVED |
| Field Layouts — Profile Page | Header fields, expandable Profile Details (1/2/3-column), required/visible flags, reorderable Bottom Section | User Profile page rendering | OBSERVED |
| Field Layouts — Onboarding Form | Field selection/order | New-member onboarding flow | OBSERVED |
| Field Layouts — Directory Card | Field selection/order | Directory listing card rendering | OBSERVED |

---

## Open Items

- ~~Whether "Who receives notifications" supports any value other than "All Community Members"~~ — **RESOLVED 2026-08-25**: By User Role and Only Super Admin also exist. See §7 above.
- Whether Feature rename changes the identifier referenced by Notifications/Permissions internally, or only the display label — TO BE CONFIRMED.
- **New 2026-08-25 (Notifications pass):** precedence between the community-wide Notifications settings and the user-level Notification Preferences relevance filter — see `../modules/community-management-notifications.md` §12, CM-NOTIF-002.
- Whether any of the settings above have a distinct per-Space configuration screen — TO BE CONFIRMED (see `module-dependency-map.md` Open Items).
- **New 2026-08-25:** whether a Membership Plan join request (which bypasses the general Join Process setting — see `../modules/community-management-settings.md` §4 CONFLICT DETECTED) behaves the same way for a genuinely *paid* plan as it did for the Free plan observed — NEEDS CONFIRMATION.
- **New 2026-08-25:** Content Visibility's exact per-module enforcement (Newsletter, Spaces, Offers especially) — see `../modules/community-management-settings.md` §3.
- **New 2026-08-25:** the identity of Identity Verification's third-party verification provider (confirmed to exist and confirmed that Networked itself does not store the data, but the provider's name is not stated in-app).
- **New 2026-08-25 (Features pass):** whether "Rename Feature" changes any identifier referenced internally by Notifications/Permissions, or only the display label, is now partially resolved for the label itself (VERIFIED: sidebar/UI label only) but the URL/route question remains TO BE CONFIRMED — see `../modules/community-management-features.md` §14.
- **New 2026-08-25 (Features pass):** the disabled-state behavior of every Feature Setting row above (existing data, direct URL/bookmark access, permission persistence) is entirely untested — no feature was toggled off in this or any prior pass. See `../modules/community-management-features.md` §9/§10/§11 and `feature-dependency-map.md`.
