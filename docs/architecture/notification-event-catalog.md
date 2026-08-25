# Notification Event Catalog

**Parent:** [`../README.md`](../README.md) · **Referenced by:** [`CLAUDE.md`](../../CLAUDE.md), [`../modules/community-management-notifications.md`](../modules/community-management-notifications.md) §18, [`notification-architecture.md`](notification-architecture.md), [`notification-dependency-map.md`](notification-dependency-map.md)

**Purpose:** this is the single source of truth for stable notification-event IDs (`NOTIF-<MODULE>-NNN`). Every other document references an event by its ID rather than restating its full description. **Do not mark an event CONFIRMED unless it was directly verified** (live UI observation or explicit business statement) — an event with no live evidence is listed as UNKNOWN/TO BE CONFIRMED, not omitted and not upgraded.

**Classification key:** CONFIRMED · OBSERVED · INFERRED · UNKNOWN · TO BE CONFIRMED.

**Columns:** Event ID · Event Name · Trigger · Source Module · Recipient · Channel · Condition · Permission Dependency · Setting Dependency · User Preference Dependency · Status.

---

## Feed

| Event ID | Event Name | Trigger | Source Module | Recipient | Channel | Condition | Permission Dependency | Setting Dependency | User Preference Dependency | Status |
|---|---|---|---|---|---|---|---|---|---|---|
| NOTIF-FEED-001 | Post Created | A user publishes a new Feed post | Feed | Per "Who receives notifications" scope (observed: reaches Community Admin for others' posts) | In-App, Email | Feed enabled; "General Posts" trigger checked | `PERM-FEED-02` (source action); recipient-side View dependency UNKNOWN | Notifications → General Posts (In App / Email); Community Settings → Content Visibility (untested interaction) | Notification Preferences → Community Notifications relevance tier (untested interaction) | OBSERVED (live inbox evidence) |
| NOTIF-FEED-002 | Post Liked | A user likes a post | Feed | UNKNOWN — no confirmed recipient | UNKNOWN | UNKNOWN | `PERM-FEED-03` (source action, confirmed to exist as a permission; notification itself unconfirmed) | Not a named row on the Notifications screen | UNKNOWN | TO BE CONFIRMED (no live evidence found or ruled out) |
| NOTIF-FEED-003 | Post Commented | A user comments on a post | Feed | UNKNOWN — candidates: post owner, prior commenters, mentioned users (none confirmed) | UNKNOWN | UNKNOWN | `PERM-FEED-04` (source action; itself ambiguous between "can comment" and "can view comments" — see `community-management-permissions.md` §6) | Not a named row on the Notifications screen | UNKNOWN | TO BE CONFIRMED |
| NOTIF-FEED-004 | Post Shared | A user shares a post to an external Networked community | Feed | UNKNOWN | UNKNOWN | UNKNOWN | `PERM-FEED-05` | Not a named row on the Notifications screen | UNKNOWN | TO BE CONFIRMED |
| NOTIF-FEED-005 | Post Mentioned | A user is @-mentioned in a Feed post or comment | Feed | The mentioned user (hypothesized, by analogy with the confirmed Chat mention mechanism) | UNKNOWN | UNKNOWN | UNKNOWN | Not a named row on the Notifications screen | Notification Preferences → "Words That Trigger Mentions" is confirmed to exist, but only demonstrated for Chat | UNKNOWN (no Feed-specific evidence; Chat equivalent is CONFIRMED, see NOTIF-CHAT-002) |
| NOTIF-FEED-006 | Post Saved | A user saves/bookmarks a post (possibly via Media Center) | Feed / Media Center | UNKNOWN | UNKNOWN | UNKNOWN | `PERM-MEDIA-01`/`03` | Not a named row on the Notifications screen | UNKNOWN | UNKNOWN — even the existence of a Feed-native "Save" as distinct from Media Center is unconfirmed |
| NOTIF-FEED-007 | Post Hidden | An admin/moderator hides a post by a specific user | Feed / Reported Content | UNKNOWN | UNKNOWN | UNKNOWN | `PERM-REPORT-03` | Not a named row on the Notifications screen | UNKNOWN | UNKNOWN |

## Content Approval

| Event ID | Event Name | Trigger | Source Module | Recipient | Channel | Condition | Permission Dependency | Setting Dependency | User Preference Dependency | Status |
|---|---|---|---|---|---|---|---|---|---|---|
| NOTIF-APPROVAL-001 | Content Submitted for Approval | A gated role's post enters the Pending Approval queue | Feed / Content Pending Approval | Admin/role with `PERM-APPROVAL-02` (hypothesized) | UNKNOWN | Two-Step Posting = On; `PERM-APPROVAL-01` unchecked for the poster | `PERM-APPROVAL-02` (reviewer side) | Permissions → Enable Two Step Posting | UNKNOWN | TO BE CONFIRMED — Two-Step Posting was Off with an empty queue in every live pass so far; event never exercised |
| NOTIF-APPROVAL-002 | Content Approved | An admin approves a pending post | Content Pending Approval | The original author (hypothesized) | UNKNOWN | Approval action taken | `PERM-APPROVAL-02` (actor side) | Permissions → Enable Two Step Posting | UNKNOWN | TO BE CONFIRMED |
| NOTIF-APPROVAL-003 | Content Declined | An admin declines a pending post | Content Pending Approval | The original author (hypothesized) | UNKNOWN | Decline action taken | `PERM-APPROVAL-02` (actor side) | Permissions → Enable Two Step Posting | UNKNOWN | TO BE CONFIRMED |
| NOTIF-APPROVAL-004 | Pending Approval Count Changed | The Pending Approval queue's item count changes | Content Pending Approval | Admin (badge/count, per BR-025) | In-App (badge, claimed) | One or more items queued | `PERM-APPROVAL-02` | Permissions → Enable Two Step Posting | UNKNOWN | TO BE CONFIRMED — BR-025 is business-stated, not screenshotted in any pass to date (queue empty every time) |

## Reported Content / Moderation

| Event ID | Event Name | Trigger | Source Module | Recipient | Channel | Condition | Permission Dependency | Setting Dependency | User Preference Dependency | Status |
|---|---|---|---|---|---|---|---|---|---|---|
| NOTIF-REPORT-001 | Content Reported | A member reports a post | Reported Content | Admin/role with `PERM-REPORT-01` (hypothesized) | UNKNOWN | A report is submitted | `PERM-REPORT-01` (View/Access), `PERM-REPORT-02` (source action) | Features → Report Content / Automated Content Moderation | UNKNOWN | TO BE CONFIRMED — queue empty in every live pass to date |
| NOTIF-REPORT-002 | Reported Content Count Changed | The Reported Content queue's item count changes | Reported Content | Admin (badge/count, per BR-025) | In-App (badge, claimed) | One or more reports queued | `PERM-REPORT-01` | Features → Report Content | UNKNOWN | TO BE CONFIRMED |

## Events

| Event ID | Event Name | Trigger | Source Module | Recipient | Channel | Condition | Permission Dependency | Setting Dependency | User Preference Dependency | Status |
|---|---|---|---|---|---|---|---|---|---|---|
| NOTIF-EVENTS-001 | Event Created | A user creates a new event/webinar | Events | Per "Who receives notifications" scope (observed live: "Gupteswar Sahu posted a new event or webinar") | In-App, Email | Events enabled; "Events" trigger checked | `PERM-EVENTS-02` | Notifications → Events (In App / Email) | Notification Preferences → Community Notifications relevance tier (untested interaction) | OBSERVED (live inbox evidence) |
| NOTIF-EVENTS-002 | Event RSVP Confirmed | A user registers/RSVPs for an event | Events | The registrant (hypothesized) | UNKNOWN | RSVP action taken | `PERM-EVENTS-03` | Not a named row on the Notifications screen | UNKNOWN | UNKNOWN |

## Career / Company / Fundraising / Polls / Ask-and-Offer-Help

| Event ID | Event Name | Trigger | Source Module | Recipient | Channel | Condition | Permission Dependency | Setting Dependency | User Preference Dependency | Status |
|---|---|---|---|---|---|---|---|---|---|---|
| NOTIF-CAREER-001 | Career Opportunity Posted | A user posts a new career opportunity | Career Opportunities | Per "Who receives notifications" scope | In-App, Email | Feature enabled; trigger checked | `PERM-CAREER-02` | Notifications → Career Opportunities | Untested | OBSERVED (trigger row confirmed live; specific event not individually captured in the inbox this pass) |
| NOTIF-COMPANY-001 | Company/Service Posted | A user posts a new company/service listing | Company Directory and Services | Per "Who receives notifications" scope | In-App, Email | Feature enabled; trigger checked | `PERM-COMPANY-02` | Notifications → Companies and Services | Untested | OBSERVED (trigger row confirmed live) |
| NOTIF-FUND-001 | Fundraising Initiative Posted | A user posts a new fundraising initiative | Fundraising Initiatives | Per "Who receives notifications" scope | In-App, Email | Feature enabled; trigger checked | `PERM-FUND-02` | Notifications → Fundraising Initiatives | Untested | OBSERVED (trigger row confirmed live) |
| NOTIF-POLLS-001 | Poll/Survey Created | A user creates a new poll or survey | Polls and Surveys | Per "Who receives notifications" scope | In-App, Email | Feature enabled; trigger checked | `PERM-POLLS-01` | Notifications → Polls and Survey | Untested | OBSERVED (trigger row confirmed live) |
| NOTIF-AOH-001 | Ask/Offer Help Post Created | A user posts any of the 5 Ask-and-Offer-Help sub-types | Ask and Offer Help | Per "Who receives notifications" scope | In-App, Email | Feature enabled; trigger checked | `PERM-AOH-02/04/06/08/10` | Notifications → Ask and Offer Help | Untested | OBSERVED (trigger row confirmed live) |

## Membership / Invitations / Applications / Referrals

| Event ID | Event Name | Trigger | Source Module | Recipient | Channel | Condition | Permission Dependency | Setting Dependency | User Preference Dependency | Status |
|---|---|---|---|---|---|---|---|---|---|---|
| NOTIF-MEMBER-001 | Community Invitation Sent | A user is invited to join a community | Invite (platform + community) | The invited individual | In-App | Invitation issued | `PERM-INVITATI-01` | Not a Notifications-screen row — appears platform-level/always-on | UNKNOWN | OBSERVED (live: "Networked Support invited you to join Harambea") |
| NOTIF-MEMBER-002 | Invitation Accepted | An invitee accepts and becomes a member | Manage Invitation / Current Users | The inviter and/or Admin | In-App (actionable, "Send Message" button) | Invitation accepted | User Management privileges (`ADMIN-PERM-11`) | Not a Notifications-screen row | UNKNOWN | OBSERVED (live, multiple instances) |
| NOTIF-MEMBER-003 | Join Request Submitted | A user requests to join under the general/Approval-Required path | Applications | Admin/role with `PERM-APPLICAT-01` | In-App | Settings → Join Process = Approval Required (or a Membership Plan join, per the Settings-pass CONFLICT DETECTED finding) | `PERM-APPLICAT-01` | Settings → Join Process | UNKNOWN | OBSERVED (live: "X requested to join the community…") |
| NOTIF-MEMBER-004 | Join Request Approved/Declined | An admin actions a join request | Applications | The applicant (hypothesized) | UNKNOWN | Approve/Decline action taken | `PERM-APPLICAT-01` | Settings → Join Process | UNKNOWN | UNKNOWN — applicant-side notification not observed |
| NOTIF-MEMBER-005 | Referral Submitted | A member refers a new person | Referrals | Admin/role with `PERM-REFERRAL-02` | UNKNOWN | Referral submitted | `PERM-REFERRAL-01`/`02` | Not a Notifications-screen row | UNKNOWN | TO BE CONFIRMED — not observed this pass |

## Profile / Platform

| Event ID | Event Name | Trigger | Source Module | Recipient | Channel | Condition | Permission Dependency | Setting Dependency | User Preference Dependency | Status |
|---|---|---|---|---|---|---|---|---|---|---|
| NOTIF-PROFILE-001 | Profile Visited | A user views another user's profile | Profile (platform layer) | The profile owner | In-App | Profile viewed | None identified | None identified | UNKNOWN | OBSERVED (live: "Someone visited your Profile") |

## Chat / In-App Messaging

| Event ID | Event Name | Trigger | Source Module | Recipient | Channel | Condition | Permission Dependency | Setting Dependency | User Preference Dependency | Status |
|---|---|---|---|---|---|---|---|---|---|---|
| NOTIF-CHAT-001 | Chat Message Received | A user sends an in-app/chat message | In-App Messaging | The message recipient | In-App, push (mobile, conditional), Email (conditional) | Recipient's own preference allows it | `PERM-MSG-01` (Permission); `REST-03` (Restriction — precedence unconfirmed) | Not admin-configurable — per-user only | Notification Preferences → Chat Notifications (For all activity / Only mentions & DMs / Never); Chat Email Notifications (On/Off, fires "when offline or away for more than 5 minutes"); push trigger conditions (Online/away/offline, Away/offline, Offline) | CONFIRMED (per-user mechanism fully captured live) |
| NOTIF-CHAT-002 | Chat Mention | A user is @-mentioned in a chat message or thread | In-App Messaging | The mentioned user | In-App, push, Email (per the same Chat channel rules as NOTIF-CHAT-001) | Message contains the user's first name, username, a channel-wide mention token (@channel/@all/@here), or a custom configured word | `PERM-MSG-01` | Not admin-configurable | Notification Preferences → "Words That Trigger Mentions" | CONFIRMED (live UI text captured verbatim) |
| NOTIF-CHAT-003 | Chat Reply Thread Notification | A new message is posted in a thread the user started or participated in | In-App Messaging | The thread participant, per their own reply-notification setting | In-App, push, Email | Per the user's own "Reply notifications" setting (3 options) | `PERM-MSG-01` | Not admin-configurable | Notification Preferences → "Reply notifications" (3 options, captured verbatim in `community-management-notifications.md` §12) | CONFIRMED (live UI text captured verbatim) |

## Newsletter

| Event ID | Event Name | Trigger | Source Module | Recipient | Channel | Condition | Permission Dependency | Setting Dependency | User Preference Dependency | Status |
|---|---|---|---|---|---|---|---|---|---|---|
| NOTIF-NEWSLETTER-001 | Newsletter Sent | An admin composes and sends a newsletter | Newsletter | Selected Subscriber-list segment (may include Non-Members, per BR-021) | Email (a distinct system from Application Notification Email — see `community-management-notifications.md` §22) | Admin manually initiates send | None identified (not Privileges-matrix-gated the same way) | Not a Notifications-screen row | Not applicable — recipient is list-membership-based, not preference-based | CONFIRMED (structural mechanism, per `community-management.md` §19) / UNKNOWN (exact send/delivery mechanics) |

## Offers

| Event ID | Event Name | Trigger | Source Module | Recipient | Channel | Condition | Permission Dependency | Setting Dependency | User Preference Dependency | Status |
|---|---|---|---|---|---|---|---|---|---|---|
| NOTIF-OFFERS-001 | Offer Created | A user creates a new Offer | Offers | UNKNOWN | UNKNOWN | UNKNOWN | `PERM-OFFERS-02` | Not a Notifications-screen row | UNKNOWN | UNKNOWN — Offers module not navigated into this pass |
| NOTIF-OFFERS-002 | Offer Published | An Offer is published/made live | Offers | UNKNOWN | UNKNOWN | UNKNOWN | `PERM-OFFERS-02` | Not a Notifications-screen row | UNKNOWN | UNKNOWN |
| NOTIF-OFFERS-003 | Offer Purchased | A user purchases an Offer | Offers / Billing / Stripe | UNKNOWN — candidates: purchaser, seller/admin | UNKNOWN | Payment completed | `PERM-OFFERS-01` (View, purchaser side) | Not a Notifications-screen row | UNKNOWN | UNKNOWN |

---

## Open Items

- The largest gap in this catalog is **recipient and channel for nearly every non-"General trigger row" event** — every NOTIF-FEED-002 through 007, all of NOTIF-APPROVAL-*, NOTIF-REPORT-*, and all of NOTIF-OFFERS-* remain UNKNOWN or TO BE CONFIRMED. None of these were fabricated to fill the table; they are listed specifically so the gap is visible and trackable.
- Content Approval and Reported Content events (NOTIF-APPROVAL-*, NOTIF-REPORT-*) could not be exercised live in any pass to date because both queues have been empty and Two-Step Posting has been Off in every test session so far. A dedicated test that submits real content under these conditions is the highest-value next step for closing this catalog's gaps — see `community-management-notifications.md` §30.
- IDs in this catalog are permanent once published, per the project's stable-ID convention (`../../CLAUDE.md` §Documentation Rules) — never renumber or reassign one, even if the underlying event is renamed in-app.
