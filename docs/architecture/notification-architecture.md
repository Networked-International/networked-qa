# Notification Architecture

**Parent:** [`../README.md`](../README.md) · **Referenced by:** [`CLAUDE.md`](../../CLAUDE.md), [`../modules/community-management.md`](../modules/community-management.md) §4

**Classification key:** CONFIRMED · OBSERVED · INFERRED · UNKNOWN · TO BE CONFIRMED.

**2026-08-25 update — full deep dive completed.** A full 30-section functional/architectural analysis of this module now lives in [`../modules/community-management-notifications.md`](../modules/community-management-notifications.md), with a companion per-event ID catalog in [`notification-event-catalog.md`](notification-event-catalog.md) and a trigger-level dependency table in [`notification-dependency-map.md`](notification-dependency-map.md). This file remains the source of truth for the two-systems distinction (§1 below) and is updated in place with the new findings; the deep-dive file analyzes behavior and relationships without duplicating this registry.

---

## 1. Two Systems That Must Not Be Conflated

1. **Trigger configuration** (`Community Management → Notifications`) — decides *which actions* generate a notification and whether each goes In-App and/or Email.
2. **Delivery infrastructure** (`Community Management → Emails`) — decides *how* an email is technically sent (connected ESP/SMTP provider: SendGrid, Amazon SES, Mailgun, Postmark, Mailchimp Transactional, or Custom SMTP). A community can have correct trigger configuration and still fail to deliver email if this layer is misconfigured. — OBSERVED (structural separation); TO BE CONFIRMED (exact runtime failure behavior).

**Known exception:** Chat notifications bypass both systems above and are configured **per-user**, not by an admin. — OBSERVED (explicit in-app statement).

---

## 2. In-App Notifications (Platform Layer)

The `/notification` inbox is a **platform-level, cross-community** aggregation: it showed entries from multiple distinct communities and a specific Space in the same list during verification. Filters observed: "All Notifications" / "Only Following," plus "Mark all as read." — OBSERVED.

## 3. User-Specific Notification Settings

- Chat: per-user control, independent of community admin configuration. — OBSERVED.
- **RESOLVED 2026-08-25:** the "user-specific notification setting" surface is the **Notification Preferences** modal, reached from the account/profile menu (`My Profile ▾ → Notification Preferences`). It has three tabs (Notifications, Display, Advanced); the Notifications tab contains a **Community Notifications** relevance filter (3 tiers: "For all important notifications" / "Only notifications relevant to me" / "No notifications"), mirrored identically for both the In-App and Email channels, plus a large set of Chat/In-App-Messaging-specific controls (Chat Notifications, Chat Sound, Chat Email Notifications, mobile push-trigger conditions, mention-word triggers, reply-thread rules). The in-app text explicitly references "Mattermost Desktop Apps" twice, an INFERRED architectural clue (not independently corroborated) that Chat/Messaging is built on or modeled after Mattermost. Full detail: [`../modules/community-management-notifications.md`](../modules/community-management-notifications.md) §12. — VERIFIED 2026-08-25

## 4. Admin / Community Notification Settings

Configured entirely at `Community Management → Notifications`: Mute All, Who Receives (All Community Members, only value observed), per-content-type In-App/Email toggles, Email Digest cadence. See `settings-dependency-map.md` §7 for the settings-level table.

---

## 5. Trigger Registry

For every known trigger: `Trigger → Source Feature → Recipient → Notification Type → Configuration Dependency → Status`.

| Trigger | Source Feature | Recipient | Notification Type | Configuration Dependency | Status |
|---|---|---|---|---|---|
| New general post published | Feed | All Community Members (per "Who receives notifications") | In-App, Email (independently toggled) | Notifications → "General Posts" toggle; Emails → ESP connection for the Email half; Features → Feed must be enabled | OBSERVED |
| New event created | Events | All Community Members | In-App, Email | Notifications → "Events" toggle | OBSERVED |
| New career opportunity posted | Career Opportunities | All Community Members | In-App, Email | Notifications → "Career Opportunities" toggle | OBSERVED |
| New company/service posted | Companies and Services | All Community Members | In-App, Email | Notifications → "Companies and Services" toggle | OBSERVED |
| New fundraising initiative posted | Fundraising Initiatives | All Community Members | In-App, Email | Notifications → "Fundraising Initiatives" toggle | OBSERVED |
| New poll/survey created | Polls and Surveys | All Community Members | In-App, Email | Notifications → "Polls and Survey" toggle | OBSERVED |
| New Ask/Offer Help post | Ask and Offer Help | All Community Members | In-App, Email | Notifications → "Ask and Offer Help" toggle | OBSERVED |
| Batched digest of the above | Any of the above | All Community Members (who have Email enabled for the relevant type) | Email only | Notifications → Email Digest frequency setting (**VERIFIED 2026-08-25: 6 options — Daily, Every other day, Twice a week, Once a week, Twice a month, Once a month**, superseding the earlier partial 3-option listing) | OBSERVED |
| Chat message received | In-App Messaging / Chat | The message recipient | In-App (and possibly push — TO BE CONFIRMED) | User's own personal notification setting, not community-admin-configured | OBSERVED |
| Someone visited your profile | Profile (platform layer) | The profile owner | In-App (observed in `/notification` inbox) | UNKNOWN — no corresponding toggle located in Community Management Notifications | TO BE CONFIRMED |
| Join request submitted | Applications | Admin/role with Applications privilege (implied) | In-App (observed in `/notification` inbox, phrased as directed at the admin) | Settings → Join Process = Approval Required; Roles & Permissions → Applications privilege for who actually receives/acts on it | OBSERVED (event occurs) / TO BE CONFIRMED (exact recipient targeting logic) |
| Join invitation accepted | Manage Invitation / Current Users | The inviter and/or admins (observed phrasing: "X accepted their invitation… They are now part of the community," with a "Send Message" action) | In-App | Invite module (invitation was issued); Roles & Permissions → User Management privileges | OBSERVED (event occurs) / TO BE CONFIRMED (exact recipient targeting logic) |
| New post in a followed Space | Spaces | Members who follow/joined that Space (per "Only Following" filter existing) | In-App | Spaces membership; Notifications config relationship to Spaces specifically is TO BE CONFIRMED | TO BE CONFIRMED |
| Content reported | Reported Content | Admin/role with "Report Content → View/Access" privilege | UNKNOWN — no explicit notification observed; only a stated red-badge/count pattern from business input | UNKNOWN (notification mechanism) — CONFIRMED (badge/count claim, per business input, not screenshotted) | TO BE CONFIRMED |
| Post pending approval submitted | Content Pending Approval | Admin/role with "Content Approval → access approval tool" privilege | UNKNOWN — same badge/count pattern claimed by business input | CONFIRMED (business-stated pattern) / TO BE CONFIRMED (mechanism) | TO BE CONFIRMED |
| Community feedback submitted | Community Feedback Center | Admin/role with "Community Feedback Center → View/Respond" privilege | UNKNOWN | UNKNOWN | TO BE CONFIRMED |
| Referral submitted | Referrals | Admin/role with "Referrals → View/Approve/Decline" privilege | UNKNOWN | UNKNOWN | TO BE CONFIRMED |

---

## 6. Notification Dependencies (Summary)

```
Notification (any type)
   ↓ requires
Feature enabled (Community Management → Features)
   ↓ requires
Notification trigger toggled on (Community Management → Notifications)
   ↓ (Email channel only) requires
ESP/SMTP connected and functional (Community Management → Emails)
   ↓ recipient resolution
Role/Privilege of the recipient (who is even allowed to see the source content) — Roles & Permissions
   ↓ exception
Chat bypasses all of the above and uses per-user settings instead
```

## Open Items

- Exact recipient-targeting logic for admin-directed notifications (join requests, reports, pending approvals, referrals, feedback) — none of these were confirmed to have a dedicated toggle in the Notifications screen; they may be always-on for privileged roles. TO BE CONFIRMED.
- ~~Whether "Who receives notifications" can be narrowed below "All Community Members"~~ — **RESOLVED** (re-confirmed live 2026-08-25): three options exist — All Community Members, By User Role, Only Super Admin.
- Whether Spaces have independent notification configuration (consistent with the "Global Setting… Space-customizable" banner seen elsewhere). TO BE CONFIRMED.
- ~~Whether push notifications exist as a distinct channel from "In-App"~~ — **PARTIALLY RESOLVED 2026-08-25:** a mobile push channel is confirmed to exist, but only for Chat ("Notification alerts are only pushed to your mobile device when your availability matches" — Online/away/offline conditions, per the Notification Preferences modal). Whether push exists for the 7 community-wide trigger types is still UNKNOWN.
- **New 2026-08-25:** whether the user-level "Community Notifications" relevance filter overrides, is overridden by, or composes with the admin-level per-trigger checkboxes — no live test toggled one against the other. See `../modules/community-management-notifications.md` §12.
- **New 2026-08-25:** no Like, Comment, or Share notification was observed in live inbox data despite Feed activity existing — genuinely unresolved whether these events notify anyone at all. See `../modules/community-management-notifications.md` §6–§8.
- **New 2026-08-25:** Content Approval and Reported Content notification/badge behavior remains untestable live — both queues have been empty and Two-Step Posting has been off in every pass to date (Settings, Permissions, and this Notifications pass). See `notification-dependency-map.md` Open Items.
- **New 2026-08-25 (Features pass):** only 7 of the application's 32 Feature-registry entries have any Notifications-screen trigger row at all (Feed, Events, Career Opportunities, Companies and Services, Fundraising Initiatives, Polls and Surveys, Ask and Offer Help) — the other 25 either use a structurally different mechanism (e.g., Newsletter's Subscriber-list send) or have no confirmed notification path whatsoever. See [`../modules/community-management-features.md`](../modules/community-management-features.md) §6/§16 and [`feature-dependency-map.md`](feature-dependency-map.md) for the full per-feature breakdown. Whether disabling one of the 7 triggered features causes its trigger row to disappear from the Notifications screen, grey out, or silently stop firing while remaining visible is unresolved — no feature was disabled in any pass to date.
