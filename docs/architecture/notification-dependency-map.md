# Notification Dependency Map

**Parent:** [`../README.md`](../README.md) · **Referenced by:** [`CLAUDE.md`](../../CLAUDE.md), [`../modules/community-management-notifications.md`](../modules/community-management-notifications.md) §28, [`notification-architecture.md`](notification-architecture.md), [`notification-event-catalog.md`](notification-event-catalog.md)

**Purpose:** a trigger-level (not event-ID-level) dependency table — for each notification trigger, what module it originates in, what Setting/Permission gates it, who receives it, through what channel, and which other module is affected. This complements `notification-event-catalog.md` (per-event IDs, one row per discrete event) with a flatter, trigger-centric view better suited to dependency/regression analysis. Do not duplicate the event catalog's full detail here — cross-reference by event ID where useful.

**Classification key:** CONFIRMED · OBSERVED · INFERRED · UNKNOWN · TO BE CONFIRMED.

---

| Trigger | Source Module | Setting | Permission | Recipient | Channel | Related Module | Status |
|---|---|---|---|---|---|---|---|
| General Posts (NOTIF-FEED-001) | Feed | Notifications → General Posts; Features → Feed; Settings → Content Visibility (untested interaction) | `PERM-FEED-02` (source); recipient-side View dependency unresolved | Per "Who receives notifications" | In-App, Email | Community Management → Notifications, Content Pending Approval (if Two-Step Posting on) | OBSERVED |
| Events (NOTIF-EVENTS-001) | Events | Notifications → Events; Features → Events | `PERM-EVENTS-02` | Per "Who receives notifications" | In-App, Email | — | OBSERVED |
| Career Opportunities (NOTIF-CAREER-001) | Career Opportunities | Notifications → Career Opportunities; Features → Career Opportunities | `PERM-CAREER-02` | Per "Who receives notifications" | In-App, Email | — | OBSERVED (trigger row) |
| Companies and Services (NOTIF-COMPANY-001) | Company Directory and Services | Notifications → Companies and Services; Features | `PERM-COMPANY-02` | Per "Who receives notifications" | In-App, Email | — | OBSERVED (trigger row) |
| Fundraising Initiatives (NOTIF-FUND-001) | Fundraising Initiatives | Notifications → Fundraising Initiatives; Features | `PERM-FUND-02` | Per "Who receives notifications" | In-App, Email | — | OBSERVED (trigger row) |
| Polls and Survey (NOTIF-POLLS-001) | Polls and Surveys | Notifications → Polls and Survey; Features | `PERM-POLLS-01` | Per "Who receives notifications" | In-App, Email | — | OBSERVED (trigger row) |
| Ask and Offer Help (NOTIF-AOH-001) | Ask and Offer Help | Notifications → Ask and Offer Help; Features | `PERM-AOH-02/04/06/08/10` | Per "Who receives notifications" | In-App, Email | — | OBSERVED (trigger row) |
| Email Digest (batched) | Any of the 7 triggers above | Notifications → Email Digest frequency (6 options) + its own Email checkbox | Same as underlying triggers | Per "Who receives notifications," Email-eligible only | Email only | Community Management → Emails (ESP) | VERIFIED 2026-08-25 (option set) / TO BE CONFIRMED (inclusion logic, timezone) |
| Chat message (NOTIF-CHAT-001/002/003) | In-App Messaging | Not admin-configurable — per-user Notification Preferences only | `PERM-MSG-01` (Permission); `REST-03` (Restriction, precedence unconfirmed) | The message recipient, per their own preference | In-App, push (mobile, conditional), Email (conditional, "offline/away 5+ min") | Roles & Permissions (Restrictions) | CONFIRMED (per-user mechanism) |
| Community Invitation Sent (NOTIF-MEMBER-001) | Invite (platform + community) | Not a Notifications-screen row — appears always-on | `PERM-INVITATI-01` | The invited individual | In-App | Manage Invitation | OBSERVED |
| Invitation Accepted (NOTIF-MEMBER-002) | Manage Invitation / Current Users | Not a Notifications-screen row | User Management privileges (`ADMIN-PERM-11`) | Inviter and/or Admin | In-App (actionable) | Current Users, Directory | OBSERVED |
| Join Request Submitted (NOTIF-MEMBER-003) | Applications | Settings → Join Process (Approval Required, or Membership-Plan-independent path per the Settings-pass CONFLICT DETECTED finding) | `PERM-APPLICAT-01` | Admin/role with Applications privilege | In-App | Community Settings (Join Process) | OBSERVED |
| Profile Visited (NOTIF-PROFILE-001) | Profile (platform layer) | None identified | None identified | The profile owner | In-App | — | OBSERVED |
| Content Submitted for Approval (NOTIF-APPROVAL-001) | Feed / Content Pending Approval | Permissions → Enable Two Step Posting | `PERM-APPROVAL-01/02` | Admin/role with `PERM-APPROVAL-02` | UNKNOWN | Feed | TO BE CONFIRMED — untestable live (queue always empty, toggle always off across all passes to date) |
| Content Approved/Declined (NOTIF-APPROVAL-002/003) | Content Pending Approval | Permissions → Enable Two Step Posting | `PERM-APPROVAL-02` | The original author (hypothesized) | UNKNOWN | Feed | TO BE CONFIRMED |
| Content Reported (NOTIF-REPORT-001) | Reported Content | Features → Report Content / Automated Content Moderation | `PERM-REPORT-01/02` | Admin/role with `PERM-REPORT-01` | UNKNOWN | Feed, Spaces | TO BE CONFIRMED — untestable live (queue always empty) |
| Referral Submitted (NOTIF-MEMBER-005) | Referrals | Not a Notifications-screen row | `PERM-REFERRAL-01/02` | Admin/role with `PERM-REFERRAL-02` | UNKNOWN | — | TO BE CONFIRMED — not observed this pass |
| Newsletter Sent (NOTIF-NEWSLETTER-001) | Newsletter | Not a Notifications-screen row — Subscriber-list-based, not trigger-based | None identified | Selected Subscriber-list segment | Email (structurally distinct from Application Notification Email) | Subscriber | CONFIRMED (structural mechanism) / UNKNOWN (exact mechanics) |
| Offer Created/Published/Purchased (NOTIF-OFFERS-001/002/003) | Offers | Not a Notifications-screen row | `PERM-OFFERS-01/02` | UNKNOWN | UNKNOWN | Billing, Stripe (hypothesized) | UNKNOWN — Offers module not navigated into this pass |
| Space post/activity (hypothesized) | Spaces | Not a Notifications-screen row; Spaces carries the same "Global Setting, Space-customizable" banner as other CM screens | `PERM-SPACES-02` | Members following/joined that Space (per the confirmed "Only Following" inbox filter) | UNKNOWN | — | TO BE CONFIRMED (carried forward unchanged from `notification-architecture.md`) |
| Admin/Moderation actions (block, remove, role change, permission change, settings change) | Community Management (various) | Not a Notifications-screen row | `PERM-CM-01/02/03/05/06/07` | UNKNOWN | UNKNOWN | All Community Management sub-screens | UNKNOWN — no evidence for or against any notification on these actions |

---

## Open Items

- Every row marked TO BE CONFIRMED for Content Approval and Reported Content shares the same root cause: both queues have been empty and their gating toggle (Two-Step Posting) has been off in every live pass conducted so far (Settings, Permissions, and this Notifications pass). A single test session that turns the toggle on and submits/reports real content would resolve most of these rows at once.
- The Permission-dependency column intentionally lists the *source-action* permission where the *recipient-side* dependency is unconfirmed — do not read a filled Permission cell as proof that permission gates the notification's delivery to a recipient; see `../modules/community-management-notifications.md` §14 for the explicit, still-open question this represents.
- No row in this table should be read as confirming a specific execution order between Setting, Permission, and User Preference — see `../modules/community-management-notifications.md` §4/§15 for the conceptual-only flow and decision models.
