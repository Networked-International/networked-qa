# Module: Community Management

**Parent:** [`../README.md`](../README.md) · **Referenced by:** [`../../CLAUDE.md`](../../CLAUDE.md)
**Related documents:** [`../architecture/module-dependency-map.md`](../architecture/module-dependency-map.md) · [`../architecture/settings-dependency-map.md`](../architecture/settings-dependency-map.md) · [`../architecture/roles-permissions-map.md`](../architecture/roles-permissions-map.md) · [`../architecture/notification-architecture.md`](../architecture/notification-architecture.md) · [`../business-rules/community-management-rules.md`](../business-rules/community-management-rules.md)

**Note on duplication:** This document describes what each screen contains and what it connects to. The full Permissions/Restrictions matrix, the full Settings-to-module mapping, and the full notification trigger table are **not repeated here** — each links out to its dedicated architecture document, which is the single source of truth for that detail.

**Classification key:** CONFIRMED (explicitly provided by the business) · OBSERVED (seen directly in the QA application UI) · INFERRED (reasonable interpretation, not explicitly verified) · UNKNOWN (not yet investigated) · TO BE CONFIRMED (needs Product/Business sign-off).

---

## 1. Community Management Overview

Community Management is the community-scoped administrative console, reached via the "Admin Pages" button on a community or directly at `/community-management/*`. — OBSERVED

Its navigation is organized into **9 groups**, each covering a cluster of related screens:

```
COMMUNITY SETTINGS   General · Settings · Permissions · Identity Verification · Notifications · Emails · Features
BRANDING             Domain · Advanced Branding · Landing Page · Website
MONETIZATION         Connect Stripe · Membership Plans · Payment History
CONTENT MODERATION   Reported Content · Content Pending Approval
GROWTH               Invite · Manage Invitation
USER MANAGEMENT      Current Users · Subscriber · Applications · Referrals
ADVANCED SETTINGS    Roles and Permissions · Customizations
PROFILE FIELDS       Custom Fields · Field Layouts
ANALYTICS            Dashboard
OTHER                App Store · Community Feedback
```
— OBSERVED (exact grouping and order as it appears in the sidebar)

A recurring structural fact, stated verbatim in-app on the Settings, Permissions, Notifications, and Roles & Permissions screens: *"Global Setting: The settings chosen here are applied to all Spaces within the community. However, Spaces can still be customized to meet their unique needs."* This means most of Community Management sets a **community-wide default** that an individual Space may override. The actual per-Space override screen has not yet been located — TO BE CONFIRMED. — OBSERVED (banner text) / TO BE CONFIRMED (override mechanism)

A separate, only partially resolved admin surface, `/admin-pages/*` ("Admin Pages"), overlaps with several Community Management categories (Website, Community, Newsletter, Offers, Memberships, Analytics, Invites, Settings). The relationship between the two consoles is unresolved — see `../architecture/module-dependency-map.md` Open Items. — TO BE CONFIRMED

---

## 2. Settings

**Screen:** `Community Management → Settings` (Community Settings group)

Five global access-control fields: community discoverability, content visibility, join process, email collection from unverified/logged-out users, and vertical-menu visibility. Full options and affected modules are documented in [`../architecture/settings-dependency-map.md`](../architecture/settings-dependency-map.md) §1 — do not duplicate here. — OBSERVED

Business framing (per original input): these settings define who can *find*, *see*, and *join* the community, and what an anonymous visitor is asked to provide. — CONFIRMED

**Deep functional analysis (2026-08-25):** a full field-by-field breakdown of all five settings — options, defaults, who can change them, and their cross-module reach into Explore, Feed and other content modules, Applications/Join Requests, Roles, Identity Verification, Billing, Landing Page, and Subscriber/Newsletter — lives in [`community-management-settings.md`](community-management-settings.md). It includes a CONFLICT DETECTED finding (Join Process is not the only gate into the Applications/Join Requests queue — a Membership Plan join request routes there independently) and a new concrete Identity Verification → Billing fee mechanism. Do not duplicate that detail here.

---

## 3. Permissions

**Screen:** `Community Management → Permissions` (Community Settings group)

A fixed set of ~12 cross-cutting administrative capabilities, each assignable "By User Role" (e.g., who can post content, who can manage users, who can adjust Community Settings). This is distinct from — and smaller than — the large per-feature Privileges matrix reached via Roles & Permissions. Full list and current role assignment: [`../architecture/roles-permissions-map.md`](../architecture/roles-permissions-map.md) §2. — OBSERVED

The "Enable Two Step Posting" toggle lives on this screen and is the direct trigger for §15 Pending Approval below. — OBSERVED

**Deep functional analysis (2026-08-25):** a full 30-section analysis of the Permission Model, the three permission surfaces (Community-Administration/Privileges/Restrictions), all 32 Privileges groups, Two-Step Posting/Content Approval, the Permission→Notification and Permission→UI Impact questions, and business rules `CM-PERM-001`–`007` lives in [`community-management-permissions.md`](community-management-permissions.md). It also documents the "Advanced Permissions" navigation-link finding and the checkbox-independence finding between Content Approval and Feed Post. Do not duplicate that detail here.

---

## 4. Notifications

**Screen:** `Community Management → Notifications` (Community Settings group)

Mute-all switch, recipient scope, a per-content-type In-App/Email toggle matrix, and an Email Digest cadence selector. Chat is explicitly excluded and controlled per-user. Full trigger registry: [`../architecture/notification-architecture.md`](../architecture/notification-architecture.md). — OBSERVED

The **Emails** screen (§ below) is delivery infrastructure that this screen depends on for its Email channel — the two are separate screens and separate concerns. — OBSERVED

**Emails** (`Community Management → Emails`): connect an ESP (SendGrid, Amazon SES, Mailgun, Postmark, Mailchimp Transactional, or Custom SMTP). No content/trigger configuration lives here — only delivery plumbing. — OBSERVED

**Deep functional analysis (2026-08-25):** a full 30-section analysis of the Notifications module — every setting, the previously-unlocated user-level Notification Preferences modal (now fully captured), live in-app notification-center evidence, per-event catalog entries, and the still-open Permission↔Notification and Restriction↔Notification questions — lives in [`community-management-notifications.md`](community-management-notifications.md), with companions [`../architecture/notification-event-catalog.md`](../architecture/notification-event-catalog.md) and [`../architecture/notification-dependency-map.md`](../architecture/notification-dependency-map.md). Do not duplicate that detail here.

---

## 5. Features

**Screen:** `Community Management → Features` (Community Settings group)

The master feature registry and switchboard for the entire community: every module has an enable/disable toggle and a rename control. This is the first thing to check when a module appears "missing" from a community. Registry groups observed:

- **Popular Features:** In-App Messaging, Feed, Courses, Directory, Newsletter, Events, Media Center, Spaces, Analytics, Polls and Surveys, Career Opportunities, Company Directory and Services, Member Following, Website Builder, Offers, Fundraising Initiatives, Ask and Offer Help, Huddle, Webinar, Monetization
- **Community Features:** Community Welcome Message, Community Guidelines and Expectations, Community Questions and Interests, Community Feedback Center
- **Moderation Features:** Report Content, Automated Content Moderation, Content Approval
- **Invitation Features:** Invitations, Applications, Referrals, Bulk Invite, Branded Emails

— OBSERVED (full registry and grouping)

Feature availability may itself be capped by the platform Billing plan tier (Basic/Premium/Premium & Elite bundles) — see [`../architecture/module-dependency-map.md`](../architecture/module-dependency-map.md). — TO BE CONFIRMED (exact tier mapping)

---

## 6. Identity Verification

**Screen:** `Community Management → Identity Verification` (Community Settings group)

On/off toggle; when on, exposes: who pays the $1.50 per-verification fee (community or member — "Charge Me" vs. "Charge the Users"), an age-restriction check, and a country-restriction check. Verification cost accrues to the community's platform Billing invoice even if the verified user is ultimately rejected by the restriction. — OBSERVED

Business framing: Identity Verification is linked to monetized communities — if enabled, a joining user must provide identity verification. — CONFIRMED

---

## 7. Domain

**Screen:** `Community Management → Domain` (Branding group)

Shows the default community URL/prefix and an "Add Custom Domain" action. Per business input, connecting a custom domain unlocks per-domain social login configuration (Google, Apple, LinkedIn, X); on the default Networked domain, social login options are shown by default on the logged-out state. Not independently reproduced in QA (no domain was available to connect). — OBSERVED (default URL, Add Custom Domain control) / CONFIRMED (business statement about social login) / TO BE CONFIRMED (reproduction)

---

## 8. Advanced Branding

**Screen:** `Community Management → Advanced Branding` (Branding group)

Theme/appearance customization beyond the basic color picker in General (a "Customize theme" flow). — OBSERVED

---

## 9. Landing Page

**Screen:** `Community Management → Landing Page` (Branding group)

This is the **Lock Screen**: the experience shown to a non-member when the community is not fully open. Configurable Header/Body/Footer content blocks, a live preview, and a "Remove Lock Screen" toggle. — OBSERVED

Business framing: the Landing Page module is the lock screen shown when the community is locked/private — only people who are part of the community can view the real content; whether/when it triggers depends entirely on the Settings module (§2). — CONFIRMED

---

## 10. Website

**Screen:** `Community Management → Website` (Branding group, marked "New")

A drag-and-drop public website builder: Header & navbar, Footer, SEO & Metadata, Tracking scripts, and custom Pages. Confirmed gated state observed: **"Domain not connected"** blocked further configuration in the sample community. — OBSERVED

Business framing: Website is used to build the community's own landing page/site, and requires a connected Custom Domain to be available to the admin. — CONFIRMED (business statement) / OBSERVED (gate present)

---

## 11. Monetization

Monetization spans three screens (§§12–13 below) plus the platform-level Billing subscription, which is a **separate, platform-layer concept** — see [`../../CLAUDE.md`](../../CLAUDE.md) §Application Layers. Do not conflate community monetization (this section) with the platform subscription the community owner pays Networked.

**Connect Stripe** (`Community Management → Connect Stripe`): community-level Stripe account connection, a prerequisite for Membership Plans. Confirmed connected in the sample community with a forward link to Membership Plans. — OBSERVED

Business framing: if the community is paid, the admin connects Stripe and creates plans; based on the plan, invite links can be generated and sent, and upon joining under a plan the user gains access to the associated applications, features, and Spaces. — CONFIRMED

---

## 12. Membership Plans

**Screen:** `Community Management → Membership Plans` (Monetization group)

Created only after Stripe is connected. Observed: a "No Cost" (Free) plan and a named plan, each "Published," each potentially scoped to a specific area (e.g., "Feed"). Plans are referenced downstream by Invite links, by Applications (each request tagged with the plan applied under), and by the public Community Profile page (plan cards displayed there). — OBSERVED

---

## 13. Payment History

**Screen:** `Community Management → Payment History` (Monetization group)

Not a native ledger — a pass-through link ("Open Dashboard") to the connected Stripe account's own dashboard. — OBSERVED

---

## 14. Reported Content

**Screen:** `Community Management → Reported Content` (Content Moderation group)

Lists reported posts across the whole community, **including inside Spaces** (explicit in-app tip), with reporter identity and count. Per business input, feeds a red-dot/count indicator in the nav so admins can see how many posts are reported — not independently screenshotted. — OBSERVED (queue, scope) / CONFIRMED (business statement about the badge) / TO BE CONFIRMED (badge itself)

Gated by the Features → "Report Content" / "Automated Content Moderation" toggles. — OBSERVED

---

## 15. Pending Approval

**Screen:** `Community Management → Content Pending Approval` (Content Moderation group)

Populated only when Permissions → "Enable Two Step Posting" is on (§3). Confirmed empty-state UI when not exercised in this pass. Per business input, admins can also approve/decline a pending post directly from the Feed page, not only from this dedicated queue, and a red-dot/count indicator shows how many posts are pending. — OBSERVED (queue, toggle dependency) / CONFIRMED (business statements about inline Feed approval and the badge) / TO BE CONFIRMED (both statements not independently reproduced)

---

## 16. Invitations

**Screen:** `Community Management → Invite` (Growth group)

Five distinct methods, all confirmed present: Invite by Link, Invite by Email, Invite by QR Code, Bulk Invite (XLSX upload for many people at once), Direct Activation (adds members immediately with auto-generated passwords and role assignment, bypassing invite-acceptance). — OBSERVED

Business framing lists the same five methods using slightly different phrasing ("invite via generating community invite link, Email invite, invite via QR Code or quick link, invite via bulk upload, invite via Direct activation by attaching excel format data with email") — terminology reconciled here; both describe the same five mechanisms. — CONFIRMED

---

## 17. Manage Invitations

**Screen:** `Community Management → Manage Invitation` (Growth group)

Three tracking views: Link Invite status (owner, role, plan, created/expiry, join count), Email Invite status, Bulk Invite Status (file-level progress). — OBSERVED

Business rule: people who accept an invite become visible in the Directory — i.e., this module is linked to Directory via Current Users. See [`../architecture/module-dependency-map.md`](../architecture/module-dependency-map.md). — CONFIRMED

---

## 18. Manage Users

**Screen:** `Community Management → Current Users` (User Management group)

Full member roster with role shown per user, bulk "Change User Role" and "Remove Users" actions, "All Role" filter. Confirmed default roles present in live data: **Owner, Admin, Moderator, Contributor, Viewer**. Business input adds that Admins can also Block users and Transfer Ownership from this area — not independently exercised. — OBSERVED (roster, bulk role/remove actions, role list) / CONFIRMED (Block/Transfer Ownership, per business input) / TO BE CONFIRMED (Block/Transfer Ownership not independently reproduced)

This module feeds Directory directly (accepted/current members appear there). — CONFIRMED

---

## 19. Subscribers

**Screen:** `Community Management → Subscriber` (User Management group)

A newsletter mailing list distinct from community membership — entries can be marked "Non Member" while still being an active newsletter subscriber. List management ("Manage Lists," "Add List") lets an admin target segments when composing a Newsletter. — OBSERVED

Business framing: the Subscriber module is linked to Newsletter — when creating a newsletter, the admin can send by selecting subscribers. — CONFIRMED

---

## 20. Applications / Join Requests

**Screen:** `Community Management → Applications` (User Management group; URL path `join-Requests`)

Incoming requests to join, each tagged with the membership plan requested, with per-request and bulk Accept/Decline ("Accept all," "Decline all"). Only populated when Settings → "What is the process to join?" is Approval Required. — OBSERVED (queue behavior) / CONFIRMED (dependency on Settings, per business input)

Business framing: admin receives requests from people who want to join and can approve/decline from here. — CONFIRMED

---

## 21. Referrals

**Screen:** `Community Management → Referrals` (User Management group)

Member-submitted referrals of new people, requiring admin review ("Invite All," "Reject All"), separate from the Applications queue. — OBSERVED

Business framing: admins can see people referred by existing community members here. — CONFIRMED

---

## 22. Roles & Permissions

**Screen:** `Community Management → Roles and Permissions` (Advanced Settings group; URL path `user-role`)

This is the largest and most cross-cutting screen in Community Management. It contains a role registry (Admin, Moderator, Contributor, Viewer observed as editable rows; Owner behaves as a fixed super-role and does not appear as an editable row) with per-role Permissions count, Restrictions count, Active-user count, and "Set Permissions" / "Set Restrictions" actions, plus "+ Add Role" for custom roles and an "Edit Advanced Permissions" link. — OBSERVED

**The full Privileges matrix (~78+ items across 33+ groups) and the full Restrictions matrix (6 peer-to-peer dimensions) are documented once, in full, in [`../architecture/roles-permissions-map.md`](../architecture/roles-permissions-map.md) — this section intentionally does not repeat them, per the project's no-duplication rule.** Business input's own enumeration of ~33 permission categories was cross-checked against the live matrix and reconciled there, with terminology preserved from both sources.

---

## 23. Customization

**Screen:** `Community Management → Customizations` (Advanced Settings group)

Default landing pages (member/non-member, web/mobile — with an explicit note that a Private community always routes non-members to the Lock Screen regardless of this setting), Directory default sort/view, Media Center default view, User Profile "Profile Completion" force-on-join toggle, Community Welcome Email toggle, Community Guidelines Email toggle. Full table: [`../architecture/settings-dependency-map.md`](../architecture/settings-dependency-map.md) §4. — OBSERVED

Business framing matches exactly: defines landing pages for members/non-members on mobile and web, directory defaults, media center defaults, profile-completion popup behavior on join, and welcome/guidelines email triggers. — CONFIRMED

---

## 24. Custom Profile Fields

**Screen:** `Community Management → Custom Fields` (Profile Fields group)

Admin-defined profile fields (Text, Single Select, Multi Select types observed), with quick-add recommended templates (Job Title, Industry, Skills & Expertise). Feeds Field Layouts (§25) and Directory's advanced search/filter. — OBSERVED (screen, types, templates) / CONFIRMED (downstream linkage, per business input)

---

## 25. Field Layouts

**Screen:** `Community Management → Field Layouts` (Profile Fields group)

Three configurable surfaces on one screen, confirmed as tabs: **Profile Page** (header fields, expandable "Profile Details" in 1/2/3-column layout, required/visible toggles, reorderable "Bottom Section" for Communities/Expertise/Experience/Education), **Onboarding Form** (shown to a new member on joining), **Directory Card** (the compact card shown in Directory listings). — OBSERVED

Business framing: admin sets up the profile page display, the onboarding form shown when a user joins, and the Directory card configuration. — CONFIRMED

---

## 26. App Store

**Screen:** `Community Management → App Store` (Other group, marked "Beta")

Third-party integrations marketplace. Confirmed listed: HubSpot, Salesforce, Calendly, Acuity Scheduling, EventON. Directly relevant to Roles & Permissions → Restrictions ("View Calendly of") and to Community Management → Permissions ("Change Third Party Tools"). — OBSERVED

---

## 27. Community Feedback

**Screen:** `Community Management → Community Feedback` (Other group)

A private, admin-only suggestion box for members (confirmed empty state in the sample community). "Send Feedback" / "View-Respond to Feedbacks" privileges exist in the Roles & Permissions matrix (§22). — OBSERVED

---

## Open Items for This Module

See [`../architecture/module-dependency-map.md`](../architecture/module-dependency-map.md) Open Items and [`../architecture/roles-permissions-map.md`](../architecture/roles-permissions-map.md) §5 for the consolidated register. Do not duplicate that list here — update it in place when an item is resolved.
