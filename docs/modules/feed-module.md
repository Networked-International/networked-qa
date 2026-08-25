# Knowledge Record: Feed Module

> Status: **Draft — information gathering in progress.**
> Application under test: https://app.qa.networked.co/ — [USER_PROVIDED, project-level]
> Entry point observed for this functionality: https://app.qa.networked.co/login — [USER_PROVIDED, provided as a QA reference link for this functionality] — see [Cross-Module Impact](#cross-module-impact) for a naming conflict this raises with the Login module.
> Last updated: 2026-08-24
>
> Legend: **VERIFIED** = confirmed by direct observation/testing of the app · **USER_PROVIDED** = stated directly by the user · **INFERRED** = logically implied by what was stated, not stated outright · **UNKNOWN** = not yet available · **NEEDS CONFIRMATION** = an open question to resolve with the user.
>
> **Relocated 2026-08-25:** this record originally lived at `C:\networked-qa\modules\feed-module.md`. It has been moved into `docs/modules/` unchanged (only same-folder cross-file links were corrected) as part of unifying this feature-testing track with the Community Management architecture track — see `../../CLAUDE.md` and `../README.md`.

---

## Module Overview
- **Module Name:** Feed — [USER_PROVIDED]
- **Application URL (QA):** https://app.qa.networked.co/login is the reference link given for reaching this functionality — [USER_PROVIDED]. The Feed screen's own URL (post-login) is not stated — [NEEDS CONFIRMATION].
- **QA reference test account:** `june01_user01@yopmail.com` / `Password` — [USER_PROVIDED] (provided "for your reference"; treated as a known test account, not as a documented business rule/field).
- **Relationship to other modules:** Touches Login (entry point), and depends on several as-yet-undocumented modules/features: Community Management (Admin Settings, Roles & Permissions, Notification Settings, 2-Step Posting), Discover, and an AI content-writing assistant — see [Cross-Module Impact](#cross-module-impact).
- **Functionalities documented so far:** 7 — "Create Post," "View Post (Feed Visibility)," "Rename and Remove Feed (Header Feature Management)," "Edit Post, Delete Post, and Multi-Community/Space Post Sharing," "Post Actions Menu (Edit, Copy Link, Save, Pin, Delete, Pin to Media Centre, Report Post)," "Feed Engagement Permissions and Notifications (Like, Comment, Reply, Collaborate, Share, Filter)," and "Feed Search and Filter (Keyword Search + Category Filters)" (see [Functionalities](#functionalities))
- Everything else about this module (full scope beyond these seven functionalities) remains UNKNOWN.
- **Scope note on Functionality #3 — [NEEDS CONFIRMATION]:** the Admin-side control is named generically ("Add / Remove Feature," not "Add / Remove Feed"), which suggests this rename/remove mechanism may be a generic Top-Header/Navigation capability shared by multiple features (of which Feed is only the example given), rather than something Feed-specific. It is documented here under Feed, per instruction, but this scoping question is flagged for product/QA confirmation and may warrant its own module record later.

## Purpose
[INFERRED, based on Functionality #1 only] To let community members — subject to role-based permissions — create and publish content to a community's Feed in several forms (free-text/rich-text posts, AI-assisted writing, media/file/link attachments, polls & surveys, structured "opportunity" posts, and help/ask posts), optionally schedule publication, optionally surface the post in a mobile "Discover" section, and have the post subject to an admin-configurable moderation (2-step approval) step before other members see it. Module-wide purpose beyond post creation is UNKNOWN.

## Users/Roles
[USER_PROVIDED, partial]
- **Community Admin** — can post with no restriction, regardless of Roles & Permissions configuration.
- **Super Admin** — referenced as one of three possible scopes to which posting can be restricted ("Only Super admin").
- **Community member(s) holding a role** — whether a given role can view the Feed and/or add a post is governed by that role's configured privileges under Roles and Permissions.
- **"By User"** — the Admin Settings permission option also allows scoping post access to specific named users rather than a whole role.
Exact role names (beyond Admin/Super Admin), the full set of configurable roles, and their default privileges are UNKNOWN — [NEEDS CONFIRMATION].

## Entry Points
- https://app.qa.networked.co/login — [USER_PROVIDED] (reference link given for this functionality; presumed to require login before reaching Feed — see Cross-Module Impact for the URL discrepancy with the previously documented Login module entry point, `https://app.qa.networked.co/social-login`).
- Within Feed: an **"Add"** button and a **"Share a Post"** control — [USER_PROVIDED] — both open the Create Post popup. Whether they are two labels for the same control or two distinct controls that lead to the same popup is UNKNOWN — [NEEDS CONFIRMATION].
- A **"3 dots"** control opens a secondary popup exposing "Ask and Offer Help," "Polls and Survey," and the four opportunity types — [USER_PROVIDED].
Exact screen name/URL for the Feed section itself is UNKNOWN — [NEEDS CONFIRMATION].

## Main Screens
1. Feed screen (list of posts) — existence implied by the functionality; exact layout/URL UNKNOWN — [INFERRED].
2. Create Post popup (opened via "Add" / "Share a Post") — [USER_PROVIDED].
3. "3 dots" options popup, listing: Ask and Offer Help, Polls and Survey, and the 4 opportunity types — [USER_PROVIDED].
4. Sub-popups opened from the 3-dots menu: Ask and Offer Help composer (Intro / Recommendation / Kudos / Advice / Help), Polls and Survey composer, Opportunity composer (Events / Career opportunities / Company and services / Fundraising initiatives) — [USER_PROVIDED], field-level detail for each UNKNOWN.
5. Discover opt-in prompt, shown conditionally when Discover is enabled for the module — [USER_PROVIDED].
6. Admin moderation/approval view for posts pending 2-step approval — existence implied, screen itself not described — [INFERRED] — [NEEDS CONFIRMATION].
7. Admin Settings screens for: post-access permission scope, 2-step posting toggle, Notification Settings, Roles and Permissions — referenced as living "under Community Management" / "Admin settings," exact screen names/paths UNKNOWN — [NEEDS CONFIRMATION].
Exact screen names/titles as shown in the UI are UNKNOWN for all of the above — [NEEDS CONFIRMATION].

## Features
[USER_PROVIDED] Rich post creation (manual or AI-assisted writing, rich-text formatting, image/video/file/link/emoji/Spotify attachments, any combination or a single attachment type), post scheduling, alternate structured post types (Ask and Offer Help, Polls and Survey, 4 opportunity types), optional Discover cross-posting, role-based Feed visibility and posting permissions, admin-unrestricted posting, configurable post-access scope, optional 2-step admin approval before publication, and role/recipient-configurable notifications (Email, in-app, mobile badge).

## Functionalities

### 1. Create Post

**1. Functionality name**
Create Post (Feed) — [USER_PROVIDED] (name derived directly from the described behavior; not a name given verbatim by the user)

**2. Purpose**
[INFERRED] Allow a permitted community member (or an unrestricted Community Admin) to compose and publish content — plain/rich text, AI-assisted text, media and link attachments, polls/surveys, or structured opportunity/help posts — to a community's Feed, optionally scheduled for future visibility and optionally surfaced in a mobile Discover section, subject to an optional admin-approval gate.

**3. Actor/User**
- Community member holding a role with Feed-view and Add-Post privileges — [USER_PROVIDED]
- Community Admin (no restriction) — [USER_PROVIDED]
- Super Admin (one of the configurable post-access scopes) — [USER_PROVIDED]
- The system, as the AI content-writing assistant — [USER_PROVIDED]
- The system/Admin, as the 2-step approval gatekeeper — [USER_PROVIDED]

**4. Preconditions**
- User is logged in — [INFERRED from the reference login link; not itself described as part of this functionality's flow]
- User's role has "View Feed" permission (Feed section must be visible to the role) — [USER_PROVIDED]
- User's role (or specific user, or Super-Admin-only, per Admin Settings) has "Add Post" permission — [USER_PROVIDED] — not required for Community Admin, who is unrestricted — [USER_PROVIDED]
- If the Discover feature is enabled for the module, the Discover opt-in prompt becomes part of the flow — [USER_PROVIDED]
- Whether "View Feed" and "Add Post" are independently configurable per role, or whether Add-Post always implies Feed-view, is UNKNOWN — [NEEDS CONFIRMATION]

**5. Trigger**
- Clicking **"Add"** or **"Share a Post"** → opens the Create Post popup — [USER_PROVIDED]
- Clicking **"3 dots"** → opens a popup listing "Ask and Offer Help," "Polls and Survey," and the 4 opportunity types; selecting any one of these opens its own Post popup — [USER_PROVIDED]

**6. Main flow**
[USER_PROVIDED]
1. User (with sufficient permission) opens Feed and clicks "Add" or "Share a Post."
2. A popup opens for content creation.
3. User writes content manually and/or asks AI to write content.
4. User formats content using the Rich Text editor.
5. User optionally attaches any combination (or just one) of: image, video (local file), video link (YouTube/Vimeo/Loom/etc.), file (local), inserted link, emoji, Spotify link.
6. User optionally sets a schedule so the post becomes visible to other users at a future time.
7. If Discover is enabled for the module, the user is asked whether this post should also appear in the Discover section (which controls whether it's shown in the Mobile Discover section).
8. User submits the post.
9. If 2-step posting is disabled, the post is published and visible to other permitted members immediately (or at the scheduled time, if scheduled).
10. If 2-step posting is enabled, the post must be approved by an Admin before other community members can view it.
11. Notifications (Email / in-app / mobile badge) fire per the community's Notification Settings, to the configured recipients (Community Owner / all community members / role-based).

**7. Alternative flows**
[USER_PROVIDED]
- **Ask and Offer Help:** via "3 dots" → "Ask and Offer Help" → user selects one of **Intro, Recommendation, Kudos, Advice, Help** → a Post popup opens scoped to that type.
- **Polls and Survey:** via "3 dots" → "Polls and Survey" → user creates a poll or survey.
- **Opportunities:** via "3 dots" → user creates one of **Events, Career opportunities, Company and services, Fundraising initiatives**.
- **Community Admin posting:** bypasses all Roles & Permissions restrictions.
Other alternative/negative flows are UNKNOWN — not described. Open questions — [NEEDS CONFIRMATION]:
- What happens when a user without "Add Post" permission attempts to post (control hidden vs. disabled vs. a blocked/error response)?
- Can a user cancel/close the Create Post popup mid-composition, and is a draft preserved?
- What happens on attachment upload failure, unsupported file type, or oversized file?
- What happens if a pasted "video link" isn't actually a recognized YouTube/Vimeo/Loom/etc. URL?
- What happens if a scheduled time is set in the past, or left invalid?
- Can a pending (2-step) post be edited or withdrawn by its author before Admin review?
- Can an Admin reject (not just approve) a pending post, and what does the author see if so?
- What happens on submitting a post with no content and no attachments at all?

**8. Success behavior**
[USER_PROVIDED]
- Post is created and, depending on the 2-step posting setting, becomes visible to other permitted members immediately or only after Admin approval.
- If scheduled, visibility to other users is deferred until the scheduled time.
- If opted into Discover, the post also becomes eligible to appear in the Mobile Discover section.
- Notifications fire per Notification Settings to the configured recipient scope.
What the user sees at intermediate/completion steps (confirmation message, where the new post appears, loading states) is UNKNOWN — [NEEDS CONFIRMATION].

**9. Failure behavior**
UNKNOWN — not described at all. No error messages, validation-failure UI, or blocking behavior were provided for any of the negative scenarios listed under Alternative flows — [NEEDS CONFIRMATION].

**10. UI behavior**
[USER_PROVIDED, partial]
- "Add" / "Share a Post" controls open a content-creation popup.
- Popup contains a Rich Text editor, an AI-write-assist action, and controls to attach image, local video, local file, a pasted video/Spotify link, an inserted link, and emoji.
- A scheduling control is available within the same popup/flow.
- A conditional Discover opt-in prompt appears if Discover is enabled for the module.
- "3 dots" opens a second popup listing Ask and Offer Help (with 5 sub-types), Polls and Survey, and the 4 opportunity types; choosing any of these opens its own Post popup.
Field-level UI detail (exact button placement, upload progress indicators, character limits, preview rendering of embeds) is UNKNOWN — [NEEDS CONFIRMATION].

**11. Fields involved**
- Content/body (rich text) — [USER_PROVIDED]
- AI-write prompt/input — [USER_PROVIDED]
- Image attachment(s) — [USER_PROVIDED]
- Video attachment (local file) — [USER_PROVIDED]
- Video link (YouTube, Vimeo, Loom, etc.) — [USER_PROVIDED]
- File attachment (local) — [USER_PROVIDED]
- Inserted link — [USER_PROVIDED]
- Emoji — [USER_PROVIDED]
- Spotify link — [USER_PROVIDED]
- Schedule date/time — [USER_PROVIDED]
- Discover opt-in (yes/no) — [USER_PROVIDED], conditional on Discover being enabled
- Poll/Survey-specific fields (e.g. question, options, duration) — UNKNOWN, not detailed beyond "User Can Create Polls and Survey" — [NEEDS CONFIRMATION]
- Opportunity-specific fields per type (Events, Career opportunities, Company and services, Fundraising initiatives) — UNKNOWN — [NEEDS CONFIRMATION]
- Ask and Offer Help-specific fields per subtype (Intro, Recommendation, Kudos, Advice, Help) — UNKNOWN — [NEEDS CONFIRMATION]

**12. Validations**
- Whether at least one of content/attachment is mandatory (vs. a fully empty post being allowed) — UNKNOWN; the description confirms a single attachment type alone is sufficient to post, but not whether zero content and zero attachments is blocked — [NEEDS CONFIRMATION]
- File type/size limits for image/video/file attachments — UNKNOWN — [NEEDS CONFIRMATION]
- Recognized-domain validation for pasted video links (YouTube/Vimeo/Loom/etc.) — UNKNOWN — [NEEDS CONFIRMATION]
- Schedule date/time must be in the future — [INFERRED, standard practice, not explicitly stated] — [NEEDS CONFIRMATION]
- Role-based Add-Post/View-Feed gating — [USER_PROVIDED] at the policy level; whether enforced client-side (hidden/disabled control) and/or server-side is UNKNOWN — [NEEDS CONFIRMATION]

**13. Business rules**
[USER_PROVIDED]
- Community Admin can post with no restriction.
- Post permission (who can Add Post) is governed by the community's Roles and Permissions configuration.
- A role must have Feed visibility before a user in that role can post to it.
- Admin Settings can scope who is allowed to post: All community members / By (specific) User / Only Super Admin.
- 2-Step Posting (Admin-configurable, enable/disable): when enabled, a new post requires Admin approval before other community members can view it; when disabled, a post is visible to other members immediately (subject to role-based Feed visibility).
- If Discover is enabled for the module, each post is asked whether it should also post to Discover, determining Mobile Discover-section visibility.
- Scheduled posts become visible to other users only at the scheduled time.
- Notification recipients (Community Owner / all community members / role-based) and channels (Email / in-app / mobile badge) are governed by the community's Notification Settings.

**14. Permissions**
[USER_PROVIDED]
- Governed by "Roles and Permissions" under Community Management: multiple user roles exist, each with its own configured privilege to Add Post.
- View-Feed is itself permission-gated per role, and is a prerequisite for that role's ability to post.
- Community Admin: unrestricted — can always post.
- Admin-configurable Post-access scope: All community members / By specific User / Only Super Admin.
The full list of role names, their default privileges, and whether View-Feed and Add-Post are independently toggleable per role are UNKNOWN — [NEEDS CONFIRMATION].

**15. API involvement**
UNKNOWN. No endpoint names, request/response shapes, upload mechanism, scheduling-job mechanism, or approval-workflow API were given — [NEEDS CONFIRMATION].

**16. Data involved**
UNKNOWN in detail. At minimum, the following must be persisted: post content (rich text), attachment references (image/video/file/link/embed metadata), a scheduled-publish timestamp (if scheduled), a Discover-visibility flag (if applicable), an approval status (pending/approved, if 2-step posting is enabled), and author/role metadata — [INFERRED, necessary for the described behavior] — exact data model is not confirmed — [NEEDS CONFIRMATION].

**17. Notifications**
[USER_PROVIDED]
- A "Notification Settings" section exists under Community Management, controlling Email, in-app, and mobile Badge notifications.
- Recipients can be configured as: the Community Owner, all community members, or a role-based subset.
Exact trigger events (e.g., fires on every new post vs. only certain post types; fires on submission vs. only after approval), and whether the post's author is notified of approval/rejection, are UNKNOWN — [NEEDS CONFIRMATION].

**18. Dependencies**
[USER_PROVIDED + INFERRED]
- **Community Management module** (Admin Settings, Roles and Permissions, Notification Settings, 2-Step Posting toggle) — referenced extensively but has no dedicated knowledge record of its own yet. Its relationship to the "Community" concept already referenced by Login/Sign Up/Social Login (as the destination users land on/create) is UNCONFIRMED — they may be the same concept under two names, or related-but-distinct — [NEEDS CONFIRMATION].
- **Discover module/feature** — a separately toggleable feature that, when enabled for "that Module," offers to surface a post in a Mobile Discover section. No dedicated record exists yet.
- **AI content-writing assistant** — a service that can write post content on request; provider/mechanism UNKNOWN.
- **Rich Text editor** component.
- **Media/file upload & storage** — [INFERRED, necessary] for image/video/file attachments.
- **Third-party embed providers** — YouTube, Vimeo, Loom, Spotify — explicitly named (unlike the OAuth providers referenced in Social Login, which remain unnamed).
- **Scheduling mechanism** — [INFERRED, necessary] to defer post visibility to a future time.
- **Notification delivery system** (Email, in-app, mobile push/badge) — the same category of undocumented dependency flagged by the Sign Up module (verification email), now with a broader scope (in-app + mobile badge, and configurable recipients/roles).
- **Login module** — the reference link for reaching this functionality (`https://app.qa.networked.co/login`) differs from the previously documented shared landing screen (`https://app.qa.networked.co/social-login`, in `login-module.md`) — see [Cross-Module Impact](#cross-module-impact).
- **Roles and Permissions system** — shared infrastructure gating both Feed visibility and Add-Post capability; scope beyond Feed is UNKNOWN.

**19. QA considerations**
[INFERRED]
- Verify the View-Feed vs. Add-Post permission separation: a role with Feed visibility but no Add-Post privilege should see Feed but not be able to post; a role without Feed visibility shouldn't see the Feed section at all.
- Verify Community Admin can always post regardless of Roles & Permissions configuration.
- Verify each of the three Post-access scopes (All members / By User / Only Super Admin) correctly restricts the Add/Share controls.
- Verify 2-step posting: when enabled, a new post is not visible to other members until an Admin approves it; when disabled, it's visible immediately (subject to role-based Feed visibility).
- Verify each attachment type individually (image, local video, local file, YouTube/Vimeo/Loom link embed, Spotify link, plain link, emoji) and in combination, and verify a post with only one attachment type and no text still succeeds.
- Verify AI-assisted content writing populates the Rich Text editor and remains user-editable afterward.
- Verify scheduled posts are not visible to other users before the scheduled time and do become visible at/after it.
- Verify the Discover opt-in prompt appears only when Discover is enabled for the module, and that the choice correctly controls Mobile Discover-section visibility.
- Verify each of the "3 dots" categories (Ask and Offer Help's 5 sub-types, Polls and Survey, the 4 opportunity types) opens its own correctly-scoped Post popup.
- Verify Notification Settings correctly route Email / in-app / badge notifications to the configured recipient scope (Owner / all members / role-based).
- **Flag for product/QA confirmation:** whether "View Feed" and "Add Post" permissions are independently configurable per role, since the description ties them together ("Based on Roles and Permissions only Users should be able to View The Feed section. If Feed is visible then only the user can Post") but doesn't state whether a role can have one without the other.
- **Flag for product confirmation:** the login URL provided for this functionality (`/login`) differs from the Login module's documented entry point (`/social-login`) — confirm whether these are the same screen, two valid entry points, or a discrepancy.

**20. Automation considerations**
[INFERRED]
- Needs seeded test accounts per role — at minimum: a role with full Feed-view + Add-Post access, a role with Feed-view but no Add-Post access, a role with neither, a Community Admin, and a Super Admin — to test the permission matrix. Only one QA reference account (`june01_user01@yopmail.com`) has been provided so far, with role unconfirmed.
- Needs a way to toggle "2-step posting" and the three Post-access scopes at the Admin Settings / Community Management level as setup/teardown steps for automated tests — UI/API path not yet confirmed.
- Media-attachment automation (image/video/file upload, pasting YouTube/Vimeo/Loom/Spotify links) needs sample media fixtures, and needs confirmation of client-side vs. server-side link validation before scripting negative cases.
- AI-generated content is likely non-deterministic — automation should assert the field is populated/editable rather than asserting exact generated text.
- Scheduled-post testing will need either a mocked/time-travel clock or a real wait — mechanism unconfirmed.
- Discover cross-module assertions (does opting in actually surface the post in a Mobile Discover section) require the Discover feature to be independently testable — not yet documented.
- Automation suites should not assume `https://app.qa.networked.co/login` and `https://app.qa.networked.co/social-login` are interchangeable entry points until the discrepancy above is resolved.

### 2. View Post (Feed Visibility)

**1. Functionality name**
View Post (Feed Visibility) — [USER_PROVIDED] (name derived directly from the described behavior; not a name given verbatim by the user)

**2. Purpose**
[INFERRED] To confirm that a successfully created/published post becomes visible in the Feed to the correct set of users, based on three layered visibility controls: the viewer's role-level "View Feed" permission, community-level content-visibility settings (logged-in vs. logged-out access), and — for Discover-opted posts — Discover's community-visibility scope; and to confirm the Feed list surfaces all such posts via scrolling.

> **Update (2026-08-24) — clarified setting names and option values, USER_PROVIDED:** a follow-up description of this same functionality names two specific community-level settings, each with two options — **"Who can discover this community"** (Internet Users / Only Community Members) and **"Who Can view the Community"** (Internet Users / Only Community Members). These read as very likely being the same two settings already referenced above under slightly different wording — "Who can discover this community" ↔ Discover's community-visibility scope (Functionality #1/#2, previously only "Only community members" was named as one option; "Internet Users" is now confirmed as the other), and "Who Can view the Community" ↔ this functionality's own "Who can view community." This mapping is highly likely given the near-identical wording, but is not explicitly confirmed by the user, so it is recorded as [NEEDS CONFIRMATION] rather than treated as settled. The second originally-named setting, "Who can view content," was not mentioned again here and remains as previously recorded, unclarified.

**3. Actor/User**
- Community member/viewer whose role has "View Feed" checked or unchecked under Roles and Permissions — [USER_PROVIDED]
- Logged-in user — [USER_PROVIDED]
- Logged-out / anonymous visitor — [USER_PROVIDED] ("Login / Logout state")
- Outside-of-community member (a user who exists but is not a member of the community in question) — [USER_PROVIDED] (Discover-only-members scenario)
- The post's author, from Functionality #1 — [INFERRED, cross-referenced]

**4. Preconditions**
- A post has already been successfully created (see [Functionality #1: Create Post](#1-create-post)) — [USER_PROVIDED]
- If 2-Step Posting is enabled, the post has presumably passed Admin approval (`rule:feed-two-step-approval`, Functionality #1) — [INFERRED, not restated in this functionality's description] — [NEEDS CONFIRMATION] whether a pending post is visible to anyone before approval
- Viewer's role has "View Feed" checked under Community Management → Roles and Permissions → Set Permission — [USER_PROVIDED]
- Community Setting values for "Who can view community" (likely = "Who Can view the Community": Internet Users / Only Community Members — [NEEDS CONFIRMATION] on the mapping) and "Who can view content" permit this viewer (including a logged-out visitor) to see the content — [USER_PROVIDED]
- If the post is Discover-visible, Discover's community-visibility setting (likely = "Who can discover this community": Internet Users / Only Community Members — [NEEDS CONFIRMATION] on the mapping) must not be "Only Community Members" for an outside-of-community viewer to see it there — [USER_PROVIDED]

**5. Trigger**
- Viewer opens the Feed (or Discover, for the outside-member case) after a post has been published — [USER_PROVIDED, implied]
- Viewer scrolls the Feed from top to bottom — [USER_PROVIDED]

**6. Main flow**
[USER_PROVIDED]
1. A post is created and published/approved (Functionality #1).
2. Viewer opens the Feed.
3. System checks the viewer's role "View Feed" permission — if checked, the Feed post list is shown; if unchecked, it is not.
4. System checks the Community Setting "Who can view community" / "Who can view content" to determine whether this content is visible to this viewer, including when logged out.
5. If the post is also Discover-visible, system checks Discover's community-visibility scope; if set to "Only community members," an outside-of-community viewer is blocked from seeing it there.
6. Viewer scrolls the Feed from top to bottom to view all posts they are permitted to see.

**7. Alternative flows**
[USER_PROVIDED]
- Viewer's role has "View Feed" **unchecked** → cannot see Feed posts.
- Community Setting does not permit logged-out viewing → an anonymous visitor cannot see the post.
- Discover's community-visibility is set to "Only community members" → outside-of-community viewers cannot see the post via Discover.
Other alternative/negative flows are UNKNOWN — not described. Open questions — [NEEDS CONFIRMATION]:
- Is a post pending 2-Step approval visible to anyone (author, admins) while pending, or fully hidden?
- If "View Feed" is checked but a Community Setting blocks the content entirely, which one wins?
- What does the Feed look like for a viewer with no visibility at all (blank state, hidden nav item, message)?
- Is pagination/infinite-scroll used, and is there a fixed page size or a "load more" control?
- What order are posts shown in (newest-first, oldest-first, algorithmic)?

**8. Success behavior**
[USER_PROVIDED]
- A viewer whose role/community/Discover settings all permit it can see the published post in the Feed.
- Scrolling top to bottom surfaces every post the viewer is permitted to see.
What confirms success visually (post position, loading indicator, etc.) is UNKNOWN — [NEEDS CONFIRMATION].

**9. Failure behavior**
UNKNOWN — no error or blocked-state UI was described for a viewer who lacks permission/visibility access — [NEEDS CONFIRMATION].

**10. UI behavior**
[USER_PROVIDED, partial]
- Feed displays a scrollable list of posts.
- Browsing "all the Post" is described as a top-to-bottom scroll, suggesting a single continuous list rather than discrete paginated pages — [INFERRED from phrasing] — [NEEDS CONFIRMATION].
Loading/pagination indicators, empty states, and "no permission" states are UNKNOWN.

**11. Fields involved**
Not a data-entry functionality; the relevant items are configuration settings that gate visibility, not fields the viewer fills in:
- "View Feed" checkbox (Roles and Permissions → Set Permission) — [USER_PROVIDED]
- "Who can view community" setting (Community Setting) — [USER_PROVIDED] — likely restated (2026-08-24) as **"Who Can view the Community"**, with confirmed options **Internet Users** / **Only Community Members** — [NEEDS CONFIRMATION] on the exact mapping
- "Who can view content" setting (Community Setting) — [USER_PROVIDED] — not restated/clarified by the 2026-08-24 update
- Discover "community visibility" setting (e.g., "Only community members") — [USER_PROVIDED] — likely restated (2026-08-24) as **"Who can discover this community"**, with confirmed options **Internet Users** / **Only Community Members** — [NEEDS CONFIRMATION] on the exact mapping

**12. Validations**
Not field validations — permission/setting checks:
- Whether "View Feed" is checked for the viewer's role — [USER_PROVIDED]
- Whether Community Setting permits the viewer's login state (logged-in/logged-out) — [USER_PROVIDED]
- Whether Discover's community-visibility scope permits an outside-of-community viewer — [USER_PROVIDED]
How these three checks combine (strict AND across all three vs. some precedence/override order) is UNKNOWN — [NEEDS CONFIRMATION].

**13. Business rules**
[USER_PROVIDED]
- A user can see Feed posts only if their role's "View Feed" permission (Roles and Permissions → Set Permission, under Community Management) is checked.
- Whether a post is visible to logged-in vs. logged-out users is governed by the Community Setting options "Who can view community" and "Who can view content."
- If a post is also opted into Discover, and Discover's community-visibility setting is "Only community members," users outside the community cannot see that post, including via Discover.
- All posts a viewer is permitted to see should be reachable by scrolling the Feed from top to bottom.
- **Update (2026-08-24):** the community-level settings gating this are named, with confirmed option values: "Who can discover this community" and "Who Can view the Community," each offering **Internet Users** or **Only Community Members** — [USER_PROVIDED]. "Internet Users" newly confirms the non-restrictive option for both settings, previously only implied.

**14. Permissions**
[USER_PROVIDED]
- "View Feed" permission — a checkbox configured per role under Roles and Permissions → Set Permission (Community Management). This confirms and sharpens the View-Feed gate already flagged in Functionality #1 (`rule:feed-view-then-post`): it is an explicit checkbox, not just an implicit privilege.
- Community-level "Who can view community" / "Who can view content" settings — apply independently of per-role permission, controlling logged-in/logged-out access. "Who can view community" is likely the same setting as "Who Can view the Community" (options: Internet Users / Only Community Members, confirmed 2026-08-24) — [NEEDS CONFIRMATION] on the mapping.
- Discover-level community-visibility scope — controls outside-of-community access when a post is also Discover-visible. Likely the same setting as "Who can discover this community" (options: Internet Users / Only Community Members, confirmed 2026-08-24) — [NEEDS CONFIRMATION] on the mapping. "Internet Users" is now confirmed as the non-restrictive option, resolving part of the earlier open question about what other values this setting supports.
Whether these three layers are evaluated independently (all must pass) or have a defined precedence is UNKNOWN — [NEEDS CONFIRMATION].

**15. API involvement**
UNKNOWN. No endpoint names, pagination mechanism (offset/cursor/page), or permission-check API were given — [NEEDS CONFIRMATION].

**16. Data involved**
UNKNOWN in detail. At minimum, viewing logic must evaluate: the post's approval/publish status (Functionality #1), the viewer's role and its View-Feed flag, the community's content-visibility settings, and the post's Discover-visibility flag plus Discover's community-visibility scope — [INFERRED, necessary for the described gating logic] — exact data model not confirmed — [NEEDS CONFIRMATION].

**17. Notifications**
Not described for this functionality (notifications for post creation/approval are covered under Functionality #1). Whether viewing a post triggers any notification (e.g., a "seen" receipt) is UNKNOWN — [NEEDS CONFIRMATION], though nothing suggests this is likely.

**18. Dependencies**
[USER_PROVIDED + INFERRED]
- **Functionality #1 (Create Post)** — a post must exist and be published (and pass 2-Step approval, if enabled) before it can be viewed.
- **Community Management → Roles and Permissions → Set Permission** ("View Feed" checkbox) — same still-undocumented module already flagged in Functionality #1.
- **Community Management → Community Setting** ("Who can view community," "Who can view content" — likely restated 2026-08-24 as "Who Can view the Community": Internet Users / Only Community Members) — a newly-named sub-area of Community Management, not previously listed alongside Admin Settings / Roles & Permissions / Notification Settings / 2-Step Posting.
- **Discover module** — its community-visibility scope (likely restated 2026-08-24 as "Who can discover this community": Internet Users / Only Community Members) gates outside-of-community access; expands the Discover dependency already flagged in Functionality #1.
- **Login module** — same reference login link/test account as Functionality #1; the same URL-mismatch question applies (see [Cross-Module Impact](#cross-module-impact)). This functionality also introduces a **logged-out** viewing scenario, which nuances but does not contradict Functionality #1's inferred "must be logged in" precondition — that inference was scoped to *creating* a post, not viewing one.

**19. QA considerations**
[INFERRED]
- Verify a role with "View Feed" checked can see Feed posts; a role with it unchecked cannot.
- Verify each combination of the Community Setting options — "Who Can view the Community" (Internet Users / Only Community Members) and "Who can view content" — and confirm what a logged-out visitor actually sees for each option.
- Verify "Who can discover this community" set to "Only Community Members" blocks outside-of-community viewers from seeing a Discover-opted post; verify "Internet Users" permits it.
- **Flag for product/QA confirmation:** confirm whether "Who can discover this community" / "Who Can view the Community" (named 2026-08-24) are literally the same settings as Discover's community-visibility scope and this functionality's own "Who can view community" (named earlier), or distinct settings that happen to overlap in wording.
- Verify combined-condition cases — e.g., "View Feed" checked plus a Community Setting that blocks logged-out viewing — to see whether the post still shows to a logged-in member of that role.
- Verify scrolling the Feed top to bottom surfaces every post the viewer is permitted to see, with no missing or duplicated posts.
- Verify a post pending 2-Step approval (Functionality #1) does not appear in the Feed to regular members while pending.
- **Flag for product/QA confirmation:** the precedence/combination logic across View-Feed permission, Community Setting, and Discover visibility is not defined — a decision table from product is needed before full negative-path coverage can be designed.

**20. Automation considerations**
[INFERRED]
- Needs seeded test data spanning the permission matrix: roles with "View Feed" checked/unchecked, "Who Can view the Community" and "Who can discover this community" each toggled between Internet Users and Only Community Members, and "Who can view content" toggled across its (still unstated) options.
- Needs a logged-out (unauthenticated) test context, in addition to the logged-in test account already provided, to test the "Who can view community/content" logged-out scenarios.
- Needs an "outside the community" test account (a valid user who is not a member of the community under test) to test the Discover members-only scenario.
- Scroll/pagination automation needs the loading mechanism confirmed (infinite scroll vs. "load more" vs. fixed pages) and a known total post count to assert completeness.
- Should be automated as a cross-cutting suite layered on top of Functionality #1's created posts, since visibility depends directly on how/whether the post was created and approved, rather than as a fully separate fixture.

### 3. Rename and Remove Feed (Header Feature Management)

**1. Functionality name**
Rename and Remove Feed (Header Feature Management) — [USER_PROVIDED] (name derived directly from the described behavior; not a name given verbatim by the user)

**2. Purpose**
[INFERRED] To let a user hide ("Remove") the Feed item from the Top Header Section's navigation, rename its displayed label at the Community level, Space level, or both simultaneously, and let an Admin restore a previously-removed feature via a dedicated Community Management screen.

**3. Actor/User**
- A general "User" — described as able to trigger the hover → 3-dots → Rename/Remove flow directly on the header — [USER_PROVIDED]; whether this is any logged-in user or restricted to certain roles is UNKNOWN — [NEEDS CONFIRMATION].
- Community Admin — explicitly named as the actor who restores a removed feature via Community Management → Add/Remove Feature — [USER_PROVIDED].

**4. Preconditions**
- Feed (or another feature) is currently shown in the Top Header Section, in order to be hovered, renamed, or removed — [INFERRED]
- For "Add" (restore): the feature must have previously been removed, so it appears as available to add back under Community Management → Add/Remove Feature — [INFERRED]
- For the dual-scope rename: the UI must present both a Community-level and a Space-level naming option together with a checkbox to apply both at once — [USER_PROVIDED]
- Whether a role needs "View Feed" permission (Functionality #2's `rule:feed-view-feed-checkbox`) to even see/act on this header item is UNKNOWN — [NEEDS CONFIRMATION]

**5. Trigger**
- Mouse-hover ("mouse move") over Feed in the Top Header Section → reveals a 3-dot icon — [USER_PROVIDED]
- Click 3 dots → reveals "Rename Feature" and "Remove Feature" options — [USER_PROVIDED]
- Click "Remove Feature" → removes Feed from the Top Header Section — [USER_PROVIDED]
- Click "Rename Feature" → opens the rename control — [USER_PROVIDED]
- Admin navigates to Community Management → "Add / Remove Feature" section and adds Feed back — [USER_PROVIDED]

**6. Main flow**
[USER_PROVIDED]

*Remove:*
1. User hovers over Feed in the Top Header Section.
2. A 3-dot icon appears.
3. User clicks the 3 dots, revealing "Rename Feature" and "Remove Feature."
4. User clicks "Remove Feature."
5. Feed is removed from the Top Header Section.

*Restore (Admin):*
1. Admin opens Community Management.
2. Admin opens the "Add / Remove Feature" section.
3. Admin adds Feed back.
4. Feed reappears on the Top Header Section.

*Rename:*
1. User hovers over Feed → clicks 3 dots → clicks "Rename Feature."
2. User enters a new name.
3. User may select a checkbox to apply the new name at both the Community level and the Space level simultaneously.
4. The feature's displayed label updates accordingly.

**7. Alternative flows**
[USER_PROVIDED + INFERRED]
- Rename without checking the "apply to both levels" checkbox — presumably applies to only one level (Community or Space), though which one by default, or whether the user picks a level explicitly, is UNKNOWN — [NEEDS CONFIRMATION].
- Other "features" beyond Feed may share this same Rename/Remove/Add mechanism, given the Admin control is generically named "Add / Remove Feature" — [INFERRED] — [NEEDS CONFIRMATION] (see the scope note in [Module Overview](#module-overview)).
Other alternative/negative flows are UNKNOWN — not described. Open questions — [NEEDS CONFIRMATION]:
- Does "Remove" hide Feed only for the acting user (a personal preference), or community/space-wide for all members? The fact that only an Admin can restore it suggests the latter, but this is not explicitly confirmed.
- Can a non-admin user restore a feature they (or someone else) removed, or is restoration always Admin-only?
- Is there a confirmation step before Remove takes effect?
- What happens if two people rename the same feature at the same time, or rename it to an empty/duplicate name?

**8. Success behavior**
[USER_PROVIDED]
- Remove: Feed disappears from the Top Header Section.
- Restore: Feed reappears on the Top Header Section.
- Rename: Feed's displayed label changes, at the Community level, Space level, or both, per the checkbox selection.
What the user sees at each step (confirmation toast, immediate vs. delayed reflection) is UNKNOWN — [NEEDS CONFIRMATION].

**9. Failure behavior**
UNKNOWN — not described. No error messages or blocking behavior were given for any scenario (e.g., invalid rename input, restoring a feature that wasn't removed) — [NEEDS CONFIRMATION].

**10. UI behavior**
[USER_PROVIDED, partial]
- Hover-to-reveal interaction: a 3-dot icon appears only on mouse-hover over the Feed header item.
- Clicking the 3 dots opens a small menu with exactly 2 options: "Rename Feature" and "Remove Feature."
- Rename presents a checkbox to apply the change at both Community and Space level simultaneously.
- Community Management has a separate "Add / Remove Feature" section (an Admin Settings screen) for restoring removed features.
Exact rename-input UI (inline field vs. modal), touch/non-hover equivalent, and confirmation dialogs are UNKNOWN — [NEEDS CONFIRMATION].

**11. Fields involved**
- New feature display name (for Rename) — [INFERRED — must be a text input, not explicitly named as a field by the user]
- "Apply to both Community and Space level" checkbox — [USER_PROVIDED]
- Feature selection/toggle in the Admin's "Add / Remove Feature" section — [INFERRED]

**12. Validations**
UNKNOWN — no validation rules were described for the rename input (e.g., length limits, empty-name prevention, duplicate names) or for the Add/Remove control — [NEEDS CONFIRMATION].

**13. Business rules**
[USER_PROVIDED]
- Removing Feed hides it from the Top Header Section.
- Only an Admin, via Community Management → Add/Remove Feature, can restore a previously-removed feature.
- A rename can be scoped to the Community level, the Space level, or both simultaneously (via a checkbox).
Whether general (non-admin) users are actually permitted to invoke Remove/Rename at all, or whether this is itself role-gated, is UNKNOWN — [NEEDS CONFIRMATION] — flagged as a potential permission-model gap given the fine-grained role gating already established for posting and viewing (Functionalities #1–#2).

**14. Permissions**
[USER_PROVIDED, partial]
- Admin: confirmed able to restore a removed feature via Community Management → Add/Remove Feature.
- General User: described as able to trigger Remove/Rename via the header's hover menu, but no role/permission gate was stated for this action — UNKNOWN whether it's open to all users, restricted by the same Roles and Permissions system already documented (Functionality #2), or its own separate permission — [NEEDS CONFIRMATION].
- Relationship between Community-level and Space-level permissions for this action is UNKNOWN — [NEEDS CONFIRMATION].

**15. API involvement**
UNKNOWN. No endpoint names or request/response shapes were given — [NEEDS CONFIRMATION].

**16. Data involved**
UNKNOWN in detail. At minimum, a per-Community (and per-Space) "feature visibility" flag and "feature display label" must be persisted for Feed — [INFERRED, necessary for the described behavior] — exact data model not confirmed — [NEEDS CONFIRMATION].

**17. Notifications**
UNKNOWN. Not stated whether other community/space members are notified when a feature is renamed, removed, or restored — [NEEDS CONFIRMATION].

**18. Dependencies**
[USER_PROVIDED + INFERRED]
- **Community Management → "Add / Remove Feature"** — a further sub-area of the still-undocumented Community Management module, alongside Roles & Permissions (View Feed, Set Permission), Notification Settings, 2-Step Posting, and Community Setting.
- **Space (new, undocumented concept)** — introduced here for the first time as a scoping level alongside Community for this rename action; no dedicated record exists, and its relationship to Community is UNKNOWN — [NEEDS CONFIRMATION].
- **Top Header Section / Navigation** (new, undocumented UI concept) — the shared chrome hosting toggleable "features," of which Feed is one named example.
- **Roles and Permissions system** (Functionality #2) — possible but unconfirmed relationship to who can Remove/Rename.

**19. QA considerations**
[INFERRED]
- Verify the 3-dot icon appears only on hover over Feed in the Top Header Section, and confirm the equivalent interaction on touch/non-hover devices (mechanism unknown).
- Verify Remove Feature hides Feed from the Top Header Section, and confirm whether this is per-user or community/space-wide.
- Verify only an Admin can access/act in Community Management → Add/Remove Feature to restore a removed feature; verify what a non-admin sees if they attempt to reach that section.
- Verify Rename updates the displayed label immediately and correctly scopes to Community-only, Space-only, or both, based on the checkbox.
- **Flag for product/QA confirmation:** whether general (non-admin) users can Remove/Rename at all, since no permission gate was described for this — unlike the explicit role gating already documented for Create Post and View Post.
- **Flag for product/QA confirmation:** whether this Rename/Remove/Add mechanism is Feed-specific or a generic capability shared by other header features (the Admin control's generic naming, "Add / Remove Feature," suggests the latter).
- Verify interaction with Functionality #2's "View Feed" permission: does a role without View Feed even see the Feed header item to hover over?

**20. Automation considerations**
[INFERRED]
- Hover-triggered UI (mouse-move to reveal the 3-dot icon) can be flaky in headless/automated browsers — confirm a reliable trigger (e.g., forced hover, focus-based fallback) before scripting.
- Needs Admin and non-admin test accounts to verify access control on Community Management → Add/Remove Feature, once permission scope is confirmed.
- Needs a test Community with an associated Space to exercise the "apply to both levels" checkbox — Space is not yet a documented, fixture-able entity.
- Rename validation tests (length limits, empty/duplicate names) cannot be scripted until validation rules are confirmed.
- Should confirm whether Remove/restore state is global (affecting all test users viewing that community/space) before designing multi-user test scenarios, to avoid test-account cross-contamination.

### 4. Edit Post, Delete Post, and Multi-Community/Space Post Sharing

**1. Functionality name**
Edit Post, Delete Post, and Multi-Community/Space Post Sharing — [USER_PROVIDED] (name derived directly from the described behavior; not a name given verbatim by the user)

**2. Purpose**
[INFERRED] To let a post be shared, at both creation and edit time, to the user's own community, one or more Spaces, and any other communities the user belongs to; to let the Discover opt-in/opt-out choice be changed at either time; to let the post's author ("Post Admin") edit their own post; and to let posts be deleted according to a role hierarchy (author for their own post; "Admin User role" and "Community Owner" for any post).

**3. Actor/User**
- The user creating or editing a post, for sharing-destination selection and the Discover toggle — [USER_PROVIDED]
- **"Post Admin user"** — can Edit their own post; can Delete their own post — [USER_PROVIDED]. Whether "Post Admin" names a distinct role or simply describes "the post's author/owner" is UNCONFIRMED — [NEEDS CONFIRMATION].
- **"Admin User role"** — can Delete their own post and other users' posts — [USER_PROVIDED]. Relationship to the "Community Admin" role already documented in Functionality #1 (`rule:feed-admin-unrestricted`, unrestricted posting) is UNCONFIRMED — [NEEDS CONFIRMATION].
- **"Community Owner"** — can Delete their own post and other users' posts — [USER_PROVIDED]. First explicit naming of an "Owner" role in this project; relationship to the "own community" concept a user lands on/creates (Login, Sign Up, Social Login) is UNCONFIRMED — [NEEDS CONFIRMATION].

**4. Preconditions**
- A post already exists, created via Functionality #1 — [INFERRED]
- The user is a member of their own community, and potentially one or more Spaces and other communities, for those to be available as sharing destinations — [USER_PROVIDED, implied by "other communities which all user part of"] — this confirms a user CAN belong to multiple communities simultaneously, bearing on an open question already flagged in `login-module.md` and `social-login-module.md` — see [Cross-Module Impact](#cross-module-impact).
- Editing or deleting a given post requires the acting user to hold the corresponding role/relationship to that post (author for Edit; author, Admin User role, or Community Owner for Delete) — [USER_PROVIDED]

**5. Trigger**
- At Create Post time: user selects sharing destinations and the Discover toggle before submitting — [USER_PROVIDED]
- At Edit Post time: Post Admin opens an existing post for editing and can change sharing destinations, the Discover toggle, and (per Functionality #1) content/attachments, then saves — [USER_PROVIDED]
- Delete: an authorized user (Post Admin for their own post; Admin User role or Community Owner for any post) triggers Delete on a post — [USER_PROVIDED]; the exact delete control/trigger location (e.g., a per-post "3 dots" menu) is not described — [INFERRED existence] — [NEEDS CONFIRMATION]

**6. Main flow**
[USER_PROVIDED]

*Sharing + Discover (Create or Edit):*
1. User opens Create Post, or Post Admin opens Edit on an existing post.
2. User composes/edits content (Functionality #1's fields).
3. User selects sharing destinations: own community, one or more Spaces, and/or other communities they belong to.
4. User enables or disables Discover for this post.
5. User submits (Create) or saves (Edit).
6. The post appears in each selected destination, subject to that destination's own visibility rules (Functionality #2) and, for a new submission, any 2-Step approval gate (Functionality #1).

*Edit:*
1. Post Admin opens an existing post they authored.
2. Post Admin modifies content, attachments, sharing destinations, and/or the Discover toggle.
3. Post Admin saves the changes.

*Delete:*
1. Post Admin (own post), Admin User role (own or others'), or Community Owner (own or others') selects Delete on a post.
2. The post is removed.

**7. Alternative flows**
[USER_PROVIDED + INFERRED]
- Sharing to multiple communities and/or multiple Spaces at once — [USER_PROVIDED] (plural "Spaces and other communities").
- A user without Edit or Delete rights on a given post presumably cannot access those controls — [INFERRED], exact UI (hidden/disabled/blocked) UNKNOWN — [NEEDS CONFIRMATION].
Other alternative/negative flows are UNKNOWN — not described. Open questions — [NEEDS CONFIRMATION]:
- Can a post pending 2-Step approval still be edited, and does editing reset its approval state?
- Is there a time limit on editing a post?
- Is a confirmation step required before Delete?
- When a post shared to multiple destinations is deleted, is it removed from all destinations at once, or per-destination?
- Can a previously-selected sharing destination be removed via Edit (un-sharing)?
- If Discover is toggled off via Edit after a post already appeared in Discover, is it retroactively hidden?

**8. Success behavior**
[USER_PROVIDED]
- The post appears in each selected sharing destination, subject to Functionality #2's visibility rules.
- The Discover-enabled state reflects the latest saved choice (from Create or Edit).
- Edit: the post's content/settings update as saved.
- Delete: the post is removed, for the roles permitted to do so.
What confirms success visually is UNKNOWN — [NEEDS CONFIRMATION].

**9. Failure behavior**
UNKNOWN — not described (e.g., behavior if a selected community/Space becomes invalid, or a delete/edit action fails) — [NEEDS CONFIRMATION].

**10. UI behavior**
[USER_PROVIDED, partial]
- The Create/Edit Post popup includes a destination-selection control for own community, Spaces, and other communities the user belongs to.
- The Create/Edit Post popup includes a Discover enable/disable toggle.
- Edit and Delete controls exist on a post, presumably visible only to users authorized for that action on that post — [INFERRED], exact UI UNKNOWN.
Exact layout/labels for the destination picker, and where Edit/Delete controls live on a post, are UNKNOWN — [NEEDS CONFIRMATION].

**11. Fields involved**
- Sharing-destination selection: own community, Space(s), other communities the user belongs to — [USER_PROVIDED]
- Discover enable/disable toggle — [USER_PROVIDED]
- All fields already documented under Functionality #1 (content, attachments, scheduling, etc.), reused when editing — [INFERRED]

**12. Validations**
- Whether at least one destination (e.g., own community) is mandatory — UNKNOWN — [NEEDS CONFIRMATION]
- A user can presumably only select communities/Spaces they are actually a member of — [USER_PROVIDED, implied]
- No other validation rules were given for Edit, Delete, or sharing — [NEEDS CONFIRMATION]

**13. Business rules**
[USER_PROVIDED]
- A user can share a post, at Create or Edit time, with their own community, one or more Spaces, and any other communities they are a member of. **Cross-reference (2026-08-24):** Functionality #6 separately describes a "Collaborate" capability ("User can Collaborate post with other communities and spaces") — whether this is the same mechanism as this multi-destination sharing, or a distinct one, is UNCONFIRMED — [NEEDS CONFIRMATION].
- Discover can be enabled or disabled at both Create time and Edit time (Functionality #1 only documented the Create-time opt-in; this confirms Edit-time toggling too).
- Post Admin (post owner) can Edit their own post.
- Post Admin can Delete their own post.
- Admin User role can Delete their own post and other users' posts.
- Community Owner can Delete their own post and other users' posts.
- No role beyond Post Admin is stated as able to Edit another user's post — [NEEDS CONFIRMATION] whether this asymmetry (Admin/Owner can delete but not edit others' posts) is deliberate or simply unmentioned.

**14. Permissions**
[USER_PROVIDED, with terminology ambiguity]
- **Post Admin:** Edit own post; Delete own post.
- **Admin User role:** Delete own post; Delete others' posts. Relationship to Functionality #1's "Community Admin" is UNCONFIRMED — [NEEDS CONFIRMATION].
- **Community Owner:** Delete own post; Delete others' posts. Relationship to the "own community" a user lands on/creates in Login/Sign Up/Social Login is UNCONFIRMED — [NEEDS CONFIRMATION].
- Whether "Post Admin" is a distinct named role or just describes "the post's author" is UNCONFIRMED — [NEEDS CONFIRMATION]; this materially affects how the permission model should be documented and tested.
- No one besides Post Admin is stated as able to Edit someone else's post — [NEEDS CONFIRMATION].

**15. API involvement**
UNKNOWN. No endpoint names or request/response shapes were given — [NEEDS CONFIRMATION].

**16. Data involved**
UNKNOWN in detail. At minimum, a post's data model must support multiple destination references (community/Space/other-community IDs), a mutable Discover-enabled flag, an editable content/attachment set, and likely an edit-history or last-modified marker — [INFERRED, necessary] — exact data model not confirmed — [NEEDS CONFIRMATION].

**17. Notifications**
UNKNOWN — not described whether Edit, Delete, or sharing to a new destination triggers any notification — [NEEDS CONFIRMATION].

**18. Dependencies**
[USER_PROVIDED + INFERRED]
- **Functionality #1 (Create Post)** — Edit reuses its compose capabilities; the Discover toggle is now confirmed available at both Create and Edit time.
- **Functionality #2 (View Post)** — sharing to multiple destinations interacts with each destination's own visibility rules.
- **Functionality #3 (Rename and Remove Feed)** — Space, introduced there as a rename-scoping level, is now also confirmed as a valid post-sharing destination.
- **Community Management (Roles & Permissions)** — "Admin User role" and "Community Owner" likely trace back to this same still-undocumented system.
- **Community module** (referenced in Login, Sign Up, Social Login) — this functionality confirms a user can belong to multiple communities simultaneously; see [Cross-Module Impact](#cross-module-impact).

**19. QA considerations**
[INFERRED]
- Verify a post can be shared to own community, one Space, multiple Spaces, one other community, and multiple other communities, in any combination, at Create time — and that the same options are available and editable at Edit time.
- Verify Discover can be toggled on/off at both Create and Edit time, and that Mobile Discover visibility reflects the latest saved state.
- Verify Post Admin (author) can Edit their own post; verify a non-author without this role cannot.
- Verify Post Admin can Delete their own post but — per what's stated — cannot delete others' posts.
- Verify Admin User role can delete both own and others' posts.
- Verify Community Owner can delete both own and others' posts.
- **Flag for product/QA confirmation:** clarify whether "Post Admin," "Admin User role" (vs. Functionality #1's "Community Admin"), and "Community Owner" are three distinct roles or overlapping terminology — this materially changes the permission test matrix.
- **Flag for product/QA confirmation:** confirm whether Admin User role / Community Owner can also Edit others' posts, since only Delete was stated for them.
- Verify a user can only select communities/Spaces they actually belong to as sharing destinations.

**20. Automation considerations**
[INFERRED]
- Needs test accounts for each named role (post author/"Post Admin," Admin User role, Community Owner, and a plain member with none of these) to test the Edit/Delete permission matrix.
- Needs a test user who is a member of multiple communities and at least one Space, to test multi-destination sharing — no such fixture confirmed yet.
- Cannot automate negative-path Edit/Delete tests (e.g., an unauthorized attempt) until the exact UI/error behavior is confirmed.
- Should verify the Discover toggle's persisted state via both the Create-time and Edit-time paths to confirm they write to the same underlying flag.

### 5. Post Actions Menu (Edit, Copy Link, Save, Pin, Delete, Pin to Media Centre, Report Post)

**1. Functionality name**
Post Actions Menu (Edit, Copy Link, Save, Pin, Delete, Pin to Media Centre, Report Post) — [USER_PROVIDED] (name derived directly from the described behavior; not a name given verbatim by the user)

**2. Purpose**
[INFERRED] To give users a per-post "3 dots" action menu — mirroring the header's 3-dot pattern from Functionality #3 — offering ownership-scoped actions (Edit, Delete for "Own Post"), universally-available actions (Copy Link, Save, Pin, available on any post regardless of author), and permission-gated actions (Pin to Media Centre for file-type posts; Report This Post for other users' posts), covering editing, deletion, external sharing (including to logged-out/non-member audiences), personal bookmarking, Feed-level pinning/filtering, cross-app media curation, and community moderation reporting.

**3. Actor/User**
- Post owner/author ("Own Post") — Edit, Delete — [USER_PROVIDED] (ties to Functionality #4's Post Admin)
- Any user who can view a post — Copy Link, Save, Pin — [USER_PROVIDED] ("Any one Posted it will should reflect," i.e. available regardless of authorship)
- A user holding the "pin to media center" permission — Pin to Media Centre — [USER_PROVIDED]
- A user viewing another member's post — Report This Post — [USER_PROVIDED] ("will reflect under other users Post"), gated by a Roles and Permissions-based Report permission
- A logged-out visitor opening a copied link — can view the post, and can Sign Up or Log in from it — [USER_PROVIDED]

**4. Preconditions**
- A post exists and is visible to the acting user per Functionality #2's visibility rules — [INFERRED]
- For Edit/Delete: acting user must be the post's owner — [USER_PROVIDED]; whether Functionality #4's Admin User role / Community Owner also see Edit/Delete on others' posts via this same menu is not restated here — [NEEDS CONFIRMATION]
- For Pin to Media Centre: the post must be a File-type post, and the acting user must hold the specific pin-to-media-center permission — [USER_PROVIDED]
- For Report: the post must belong to another user, and the acting user must hold the Report permission under Roles and Permissions — [USER_PROVIDED]
- For Copy Link's sign-up/login branch: the visitor must not already be logged in — [INFERRED]

**5. Trigger**
- User clicks the 3 dots on a post — [USER_PROVIDED]
- Menu shows Edit, Copy link to post, Save this post, Pin to Post, Delete (Edit/Delete: own post only); Pin to Media Centre (file-type posts, permission-gated); Report This Post (other users' posts, permission-gated) — [USER_PROVIDED]
- User clicks one of the menu options — [USER_PROVIDED]

**6. Main flow**
[USER_PROVIDED]
1. User clicks 3 dots on a post.
2. Menu opens, filtered by ownership (Edit/Delete: own post only; Report: other users' posts only), permission (Pin to Media Centre, Report), and post type (Pin to Media Centre: file-type only).
3. User selects an action:
   - **Edit** → opens the post for editing (Functionality #4).
   - **Delete** → removes the post (Functionality #4).
   - **Copy link to post** → copies a shareable link to the clipboard; can be shared on social media or "networked chat"; opens correctly for both logged-in and logged-out viewers, and offers Sign Up/Login to a logged-out visitor. **Update (2026-08-24, Functionality #6):** external social-media sharing is also confirmed to support a QR code, in addition to the copied link — whether the QR code encodes this same link or a distinct mechanism is UNCONFIRMED — [NEEDS CONFIRMATION].
   - **Save this post** → adds the post to the user's saved posts; a Feed filter surfaces saved posts. **Confirmed (2026-08-24, Functionality #7):** "Saved" is one of the named Feed filter categories.
   - **Pin to Post** → pins the post to the top of the Feed; clicking the pinned post filters to pinned posts. **Confirmed (2026-08-24, Functionality #7):** "Pinned" is one of the named Feed filter categories.
   - **Pin to Media Centre** → adds the file-type post's media to the Media Centre.
   - **Report This Post** → reports the post (destination/workflow not described).

**7. Alternative flows**
[USER_PROVIDED]
- Copy Link opened by a logged-out visitor → post is viewable while logged out, and the visitor can Sign Up or Log in directly from that link.
- Copy Link opened by a logged-in visitor → post opens directly.
Other alternative/negative flows are UNKNOWN — not described. Open questions — [NEEDS CONFIRMATION]:
- Does a copied link bypass Discover's "Only community members" visibility scope (Functionality #2's `rule:feed-discover-members-only`) for an outside visitor, or is the visitor still blocked/prompted to join?
- What happens if a user without the Report permission somehow reaches a post — is Report hidden, or blocked with a message?
- Is there a reason-selection or confirmation step after clicking Report, or is it submitted immediately?
- Can a user un-save or un-pin a post they previously saved/pinned?
- Can more than one post be pinned at a time, and if so, how are multiple pinned posts ordered?
- Is "Pin to Post" a personal (per-user) pin, or a community/space-wide pin visible to everyone (echoing the same per-user-vs-global ambiguity already flagged for Remove Feature in Functionality #3)?

**8. Success behavior**
[USER_PROVIDED]
- Copy Link: link is copied, shareable externally, and functional in both logged-in and logged-out states, including offering Sign Up/Login.
- Save: post appears in a "saved posts" filter in Feed.
- Pin: post appears at the top of Feed and is filterable by clicking it.
- Pin to Media Centre: the file appears in the Media Centre (further behavior UNKNOWN, since Media Centre is itself undocumented).
- Report: the post is reported (outcome/destination UNKNOWN).
What confirms success visually for each action (toast, icon state change) is UNKNOWN — [NEEDS CONFIRMATION].

**9. Failure behavior**
UNKNOWN — not described for any of the seven actions — [NEEDS CONFIRMATION].

**10. UI behavior**
[USER_PROVIDED, partial]
- A "3 dots" control on each post opens the menu.
- Menu items are conditional: Edit/Delete (own post only); Copy Link/Save/Pin (any post); Pin to Media Centre (file-type posts, permission-gated); Report This Post (other users' posts, permission-gated).
- Pinned posts appear at the top of Feed and are clickable as a filter.
- Saved posts are filterable within Feed.
Exact icon/labels, confirmation dialogs, and success/error feedback UI are UNKNOWN — [NEEDS CONFIRMATION].

**11. Fields involved**
None described as data-entry fields — these are action triggers, not forms. Report may involve a reason field, but this is not stated — UNKNOWN — [NEEDS CONFIRMATION].

**12. Validations**
UNKNOWN — no validation rules given (e.g., can the same post be reported more than once by the same user; Pin to Media Centre implicitly excluded for non-file posts per "For any File type Post," but no explicit validation message was described) — [NEEDS CONFIRMATION].

**13. Business rules**
[USER_PROVIDED]
- Edit and Delete are available, via this menu, only on the acting user's own post.
- Copy Link, Save, and Pin are available on any post regardless of who posted it.
- Pin to Media Centre is available only for File-type posts, and only to users holding the specific pin-to-media-center permission.
- Report This Post is available only on other users' posts, and only to users holding the Report permission under Roles and Permissions.
- A post's shareable link works in both logged-in and logged-out states, and can lead a logged-out visitor into Sign Up or Login.
- Saved posts are filterable within Feed; pinned posts appear at the top of Feed and are filterable by clicking them.

**14. Permissions**
[USER_PROVIDED, partial]
- Edit/Delete: gated by post ownership; this menu confirms Edit/Delete live here for "Own Post," but does not restate whether Functionality #4's Admin User role/Community Owner also see these options on others' posts via this same menu — [NEEDS CONFIRMATION].
- Pin to Media Centre: gated by a specific permission, described only as "linked with the Permission section" — exact permission name and where it is configured beyond that is UNKNOWN.
- Report This Post: gated by a permission under "Roles and permission" (Community Management).
- Copy Link, Save, Pin to Post: no permission gate stated beyond being able to view the post at all.

**15. API involvement**
UNKNOWN. No endpoint names or request/response shapes were given — [NEEDS CONFIRMATION].

**16. Data involved**
UNKNOWN in detail. At minimum: a shareable link/slug per post; a per-user "saved posts" list; a pinned-post flag/state (scope — per-user vs. community-wide — unconfirmed); a Media Centre association for file-type posts; and report records (reporter, reported post, reason if any) — [INFERRED, necessary] — exact data model not confirmed — [NEEDS CONFIRMATION].

**17. Notifications**
UNKNOWN — not stated whether Report triggers a notification to an Admin/moderator, or whether Pin, Save, or Pin to Media Centre notify anyone — [NEEDS CONFIRMATION].

**18. Dependencies**
[USER_PROVIDED + INFERRED]
- **Functionality #2 (View Post)** — a post must be visible to the user to act on it via this menu; Copy Link's logged-in/logged-out behavior directly extends Functionality #2's Community Setting visibility rules.
- **Functionality #4 (Edit/Delete)** — this menu is the confirmed UI location for those actions.
- **Community Management → Roles and Permissions** — gates both Pin to Media Centre and Report This Post; reinforces this still-undocumented dependency.
- **Media Centre (new, undocumented)** — introduced here for the first time as the destination for "Pin to Media Centre."
- **Login and Sign Up modules** — a copied post link is a previously-undocumented alternate entry point offering inline Sign Up/Login for a logged-out visitor — see [Cross-Module Impact](#cross-module-impact).
- **Discover (Functionality #1/#2)** — open question whether a copied link bypasses Discover's "Only community members" visibility scope.

**19. QA considerations**
[INFERRED]
- Verify Edit/Delete appear only on the acting user's own post via this menu; verify behavior for Admin User role/Community Owner on others' posts (per Functionality #4) once confirmed.
- Verify Copy Link, Save, and Pin appear on every post regardless of author.
- Verify Pin to Media Centre appears only on file-type posts and only for users with the relevant permission; verify its absence for text-only posts and for users without the permission.
- Verify Report This Post appears only on other users' posts (not own), and only for users with the Report permission.
- Verify a copied link opens the post correctly for a logged-in user and a logged-out visitor, and offers Sign Up/Login from the logged-out state.
- **Flag for product/QA confirmation:** does a copied link bypass Discover's "Only community members" restriction for an outside visitor, or is the visitor still blocked/prompted to join?
- Verify Save correctly filters into a "saved posts" view in Feed, and that un-saving (if it exists) removes it from that filter.
- Verify Pin correctly surfaces the post at the top of Feed and that clicking it filters to pinned posts; confirm whether pinning is personal or community-wide.
- **Flag for product/QA confirmation:** what happens after Report This Post is submitted — is there a review queue, a notification, or a visible outcome to test against?

**20. Automation considerations**
[INFERRED]
- Needs test posts of both file-type and non-file-type to test Pin-to-Media-Centre's conditional visibility.
- Needs test accounts with and without the Pin-to-Media-Centre and Report permissions to test the permission gating.
- Needs a logged-out browser/session context to test Copy Link's logged-out viewing and inline Sign Up/Login.
- Cannot automate Report's downstream/success behavior until the reporting workflow and destination are confirmed.
- Save/Pin state persistence should be tested across sessions (does a saved/pinned post remain saved/pinned after logout-login) — mechanism unconfirmed.

### 6. Feed Engagement Permissions and Notifications (Like, Comment, Reply, Collaborate, Share, Filter)

**1. Functionality name**
Feed Engagement Permissions and Notifications (Like, Comment, Reply, Collaborate, Share, Filter) — [USER_PROVIDED] (name derived directly from the described behavior; not a name given verbatim by the user)

**2. Purpose**
[INFERRED] To define the Feed-specific permission set — Add Likes, Add/View Comments, Share, and Filter — configurable under Community Management → Roles and Permissions → Set Permission (with Community Admin exempt from all of them), the engagement behaviors those permissions gate (liking, commenting, replying, collaborating a post across communities/Spaces, and sharing internally/externally including via QR code), and the notification rules that fire when a post is liked, commented on, replied to, or a user is tagged in a comment.

**3. Actor/User**
- **Community Admin** — exempt from all four Feed permissions ("not required any permission") — [USER_PROVIDED]
- **Any other user/role** — subject to Add Likes, Add/View Comments, Share, and Filter, per their role's configuration — [USER_PROVIDED]
- **Post Admin** (post's author) — receives notifications when their post is liked or commented on — [USER_PROVIDED]
- **The original commenter** — receives a notification when someone replies to their comment — [USER_PROVIDED]
- **A tagged user** — receives a notification when tagged in a comment — [USER_PROVIDED]

**4. Preconditions**
- A post exists and is visible to the user, per Functionality #2's View Feed gating — [INFERRED, not restated here]
- The acting user's role holds the relevant permission (Add Likes / Add-View Comments / Share / Filter), unless the user is Community Admin — [USER_PROVIDED]
- For a tag notification: the comment or reply must include a tag/mention of another user — [USER_PROVIDED, implied]
- For Collaborate: the user belongs to the other community/Space being collaborated with — [INFERRED], consistent with Functionality #4's sharing precondition

**5. Trigger**
- User clicks Like on a post — [USER_PROVIDED]
- User submits a comment on a post, or a reply to an existing comment — [USER_PROVIDED]
- User initiates Collaborate to associate the post with other communities/Spaces — [USER_PROVIDED]
- User initiates Share (internal, external, copied link, or QR code) — [USER_PROVIDED]
- User applies a Filter in Feed — [USER_PROVIDED]

**6. Main flow**
[USER_PROVIDED]

*Like:*
1. User (with Add Likes permission, or Community Admin) views a post.
2. User clicks Like.
3. Post Admin (the post's author) receives an Email and an in-app notification.

*Comment / Reply:*
1. User (with Add/View Comments permission, or Community Admin) views a post and its comments.
2. User writes a comment → Post Admin receives an Email and an in-app notification.
3. User writes a reply to another user's comment → that original commenter receives an Email and an in-app notification.
4. If the comment or reply tags another user → the tagged user receives an Email and an in-app notification.

*Collaborate:*
1. User collaborates the post with other communities and/or Spaces they belong to.

*Share:*
1. User shares the post internally, externally, via a copied link, or externally to social media with a QR code.

*Filter:*
1. User (with Filter permission, or Community Admin) applies a filter in Feed.

**7. Alternative flows**
[USER_PROVIDED + INFERRED]
- Community Admin performs any of the above without needing the underlying permission.
- A user without the relevant permission presumably cannot Like/Comment/Share/Filter — [INFERRED], exact UI (hidden/disabled/blocked) UNKNOWN — [NEEDS CONFIRMATION].
Other alternative/negative flows are UNKNOWN — not described. Open questions — [NEEDS CONFIRMATION]:
- Can a user un-like a post, or edit/delete their own comment/reply?
- Is "Add / View Comments" one combined permission, or are adding and viewing comments separately permissioned?
- If a user lacks Functionality #2's "View Feed" permission, does that override/block all of these regardless of the Add Likes/Comments/Share/Filter permissions?
- Is there a limit on tags per comment, or on reply-nesting depth?
- Does the QR code encode the same link as Functionality #5's Copy Link, or a distinct mechanism?

**8. Success behavior**
[USER_PROVIDED]
- Like: the post's like state updates, and Post Admin is notified via Email + in-app.
- Comment: the comment appears under the post, and Post Admin is notified via Email + in-app.
- Reply: the reply appears under the parent comment, and the original commenter is notified via Email + in-app.
- Tag: the tagged user is notified via Email + in-app, whether the tag was in a top-level comment or a reply.
- Collaborate: the post becomes associated with the additional community/Space.
- Share: a link and/or QR code is generated and usable externally.
What confirms success visually (like-icon state, comment-thread update, share confirmation) is UNKNOWN — [NEEDS CONFIRMATION].

**9. Failure behavior**
UNKNOWN — not described (e.g., what a user without the relevant permission sees when attempting these actions) — [NEEDS CONFIRMATION].

**10. UI behavior**
[USER_PROVIDED, partial]
- Like and Comment/Reply controls exist on each post — [INFERRED, necessary], exact UI UNKNOWN.
- Collaborate, Share (internal/external/QR code), and Filter controls exist somewhere in the Feed/post UI — [INFERRED], exact placement UNKNOWN; Share overlaps with the Copy Link action already documented in Functionality #5.
Exact icons, comment-thread nesting UI, and QR code presentation are UNKNOWN — [NEEDS CONFIRMATION].

**11. Fields involved**
- Comment/reply text content — [INFERRED]
- User tag/mention within a comment or reply — [USER_PROVIDED]
- Filter selection criteria — **Update (2026-08-24, Functionality #7):** now confirmed as a specific list of 15 categories (Recent, Pinned, Saved, Scheduled Post, Following, Updated, Polls, Survey, Intros, Advice, Recommendation, Help, Events, Career opportunities, Fundraising, Company and services), plus a separate keyword-search field — [USER_PROVIDED]

**12. Validations**
UNKNOWN — no validation rules were given for comment length, tag resolution, or filter inputs — [NEEDS CONFIRMATION].

**13. Business rules**
[USER_PROVIDED]
- Feed's Roles and Permissions → Set Permission includes four permissions: Add Likes, Add/View Comments, Share, and Filter.
- Community Admin is exempt from all four; every other role/user is subject to them.
- Liking a post notifies the Post Admin (Email + in-app).
- Commenting on a post notifies the Post Admin (Email + in-app).
- Replying to another user's comment notifies that commenter (Email + in-app), separately from the Post Admin's own notification for top-level comments.
- Tagging a user in a comment or reply notifies the tagged user (Email + in-app).
- Users can collaborate a post with other communities and Spaces.
- Users can share a post internally, externally, via a copied link, and externally to social media with a QR code.

**14. Permissions**
[USER_PROVIDED, with one open item]
- **Add Likes** — required to like a post; Community Admin exempt.
- **Add / View Comments** — required to comment on / view comments on a post; Community Admin exempt. Whether "Add" and "View" are one combined permission or two separate ones is UNCONFIRMED — [NEEDS CONFIRMATION] (unlike Functionality #2's separately-named "View Feed").
- **Share** — required to share a post; Community Admin exempt.
- **Filter** — required to use Feed filters; Community Admin exempt. **Update (2026-08-24):** Functionality #7 names the concrete filter list this permission likely gates; whether it also gates the separate keyword-search field is UNCONFIRMED — [NEEDS CONFIRMATION].
- Relationship of these four permissions to Functionality #2's "View Feed" checkbox and to Functionality #1/#4's post-access-scope settings is UNCONFIRMED — [NEEDS CONFIRMATION].

**15. API involvement**
UNKNOWN. No endpoint names or request/response shapes were given — [NEEDS CONFIRMATION].

**16. Data involved**
UNKNOWN in detail. At minimum: a likes collection/count per post, a threaded comments/replies data model, tag/mention references within comments, and notification records per event type — [INFERRED, necessary] — exact data model not confirmed — [NEEDS CONFIRMATION].

**17. Notifications**
[USER_PROVIDED — the first concretely specified Feed notification rules in this project]
- Like on a post → Post Admin: Email + in-app.
- Comment on a post → Post Admin: Email + in-app.
- Reply to another user's comment → that commenter: Email + in-app.
- Tag in a comment or reply → tagged user: Email + in-app.
These narrow, but do not fully resolve, the broader open question (Functionality #1) of which events trigger Notification Settings-governed notifications. Mobile Badge notifications (one of the three channels named in Functionality #1's Notification Settings) are not mentioned here — only Email and in-app were stated — [NEEDS CONFIRMATION] whether Badge notifications also fire for these four events.

**18. Dependencies**
[USER_PROVIDED + INFERRED]
- **Community Management → Roles and Permissions → Set Permission** — reinforces this still-undocumented dependency, now with four additional named Feed-specific permissions.
- **Functionality #2 (View Feed)** — likely a prerequisite to all of these actions, though not explicitly restated here.
- **Functionality #4 (multi-destination sharing)** — "Collaborate" may be the same capability described again under new terminology, or a distinct one — [NEEDS CONFIRMATION], cross-referenced there.
- **Functionality #5 (Post Actions Menu / Copy Link)** — Share/Copy Link overlaps with this functionality's "share internally, externally, and copied link"; QR code is new information folded into Functionality #5's Copy Link understanding.
- **Notification Settings (Functionality #1's Community Management sub-area)** — likely governs these Like/Comment/Reply/Tag notifications too, though the previously-described recipient-scope options (Owner / all members / role-based) don't map cleanly onto "notify the specific post author/commenter/tagged user" — [NEEDS CONFIRMATION] on how these reconcile.

**19. QA considerations**
[INFERRED]
- Verify Community Admin can Like, Comment, Reply, Share, Collaborate, and Filter without needing any permission.
- Verify a non-admin user without each specific permission (Add Likes / Add-View Comments / Share / Filter) cannot perform that action, and can once granted.
- Verify liking a post sends the Post Admin both an Email and an in-app notification.
- Verify commenting on a post sends the Post Admin both an Email and an in-app notification.
- Verify replying to a comment sends the original commenter both an Email and an in-app notification, distinct from the Post Admin's own comment notification.
- Verify tagging a user sends that tagged user both an Email and an in-app notification, in both top-level-comment and reply scenarios.
- Verify whether a Post Admin liking/commenting on their own post produces a redundant self-notification.
- **Flag for product/QA confirmation:** is "Collaborate" the same capability as Functionality #4's multi-destination sharing, or a separate feature?
- **Flag for product/QA confirmation:** do mobile Badge notifications also fire for Like/Comment/Reply/Tag, since only Email + in-app were stated here?
- Verify QR code sharing produces a link equivalent to (or distinct from) Functionality #5's Copy Link.

**20. Automation considerations**
[INFERRED]
- Needs test accounts with each individual permission granted/revoked (Add Likes, Add/View Comments, Share, Filter), plus a Community Admin account, to test the permission matrix.
- Needs email and in-app notification inspection tooling (test-mail inbox, or an API/DB check for in-app notification records) to verify the four notification rules.
- Needs multi-user test scenarios (Post Admin, a commenter, a replier, a tagged user) to confirm each notification lands on the correct recipient only.
- QR code testing needs a scanner/decoder step, or a way to inspect the encoded URL directly; confirm whether it's automatable without a physical/virtual camera.
- Collaborate/Share-to-multiple-destinations automation can likely reuse Functionality #4's fixtures, pending confirmation that Collaborate is the same mechanism.

### 7. Feed Search and Filter (Keyword Search + Category Filters)

**1. Functionality name**
Feed Search and Filter (Keyword Search + Category Filters) — [USER_PROVIDED] (name derived directly from the described behavior; not a name given verbatim by the user)

**2. Purpose**
[INFERRED] To let a user narrow the Feed to posts of interest either by free-text keyword search, or by selecting one of a fixed set of named category filters (Recent, Pinned, Saved, Scheduled Post, Following, Updated, Polls, Survey, Intros, Advice, Recommendation, Help, Events, Career opportunities, Fundraising, Company and services), several of which correspond to post types or post states already documented under other Feed functionalities.

**3. Actor/User**
- Any user viewing the Feed — [USER_PROVIDED], subject to Functionality #6's "Filter" permission unless the relationship between that permission, keyword search, and this named category list is clarified — [NEEDS CONFIRMATION].
- Whether Community Admin's blanket exemption (Functionality #6) also applies to keyword search specifically (as opposed to just the category filters) is UNKNOWN — [NEEDS CONFIRMATION].

**4. Preconditions**
- The user can view the Feed per Functionality #2's visibility gating — [INFERRED, not restated here].
- The user holds the "Filter" permission (Functionality #6), if that permission indeed governs this feature — [NEEDS CONFIRMATION].
- Posts matching a given category exist (e.g., at least one post has been Pinned, Saved, or Scheduled) for that filter to return results — [INFERRED].

**5. Trigger**
- User types a keyword into a Feed search field — [USER_PROVIDED].
- User selects one of the named filter categories — [USER_PROVIDED].

**6. Main flow**
[USER_PROVIDED]
1. User opens the Feed.
2. User either (a) enters keywords into a search field, or (b) selects a filter category from the list: Recent, Pinned, Saved, Scheduled Post, Following, Updated, Polls, Survey, Intros, Advice, Recommendation, Help, Events, Career opportunities, Fundraising, Company and services.
3. The Feed updates to show only posts matching the keyword or the selected category.

**7. Alternative flows**
UNKNOWN — not described. Open questions — [NEEDS CONFIRMATION]:
- Can keyword search and a category filter be combined/applied simultaneously, or are they mutually exclusive?
- Can more than one category filter be selected at once, or is selection single-choice?
- Is there a way to clear the filter/search and return to the unfiltered Feed, and what does that control look like?
- What happens when a filter/search returns zero matching posts (empty state)?

**8. Success behavior**
[INFERRED] The Feed displays only the posts matching the entered keyword or the selected category. Exact match behavior (substring vs. whole-word, case sensitivity, which fields are searched — post text only, or also attachments/comments) is UNKNOWN — [NEEDS CONFIRMATION].

**9. Failure behavior**
UNKNOWN — not described (e.g., what appears for a keyword with no matches, or for a category with no posts) — [NEEDS CONFIRMATION].

**10. UI behavior**
[INFERRED] A search input and a set of filter category options exist somewhere in the Feed UI. Exact placement, whether categories appear as a dropdown/chip list/tab bar, and whether the active filter is visibly indicated, are UNKNOWN — [NEEDS CONFIRMATION].

**11. Fields involved**
- Keyword search text field — [USER_PROVIDED].
- Filter category selection, one of: Recent, Pinned, Saved, Scheduled Post, Following, Updated, Polls, Survey, Intros, Advice, Recommendation, Help, Events, Career opportunities, Fundraising, Company and services — [USER_PROVIDED].

**12. Validations**
UNKNOWN — no rules given for keyword length/format, or for whether filter selection is required/optional — [NEEDS CONFIRMATION].

**13. Business rules**
[USER_PROVIDED]
- The Feed can be searched by free-text keyword.
- The Feed can be filtered by a fixed list of 15 named categories: Recent, Pinned, Saved, Scheduled Post, Following, Updated, Polls, Survey, Intros, Advice, Recommendation, Help, Events, Career opportunities, Fundraising, Company and services.
- Several of these categories map to concepts already documented elsewhere in this module — [INFERRED cross-references, not stated by the user]:
  - **Pinned** → the "Pin to Post" action (Functionality #5).
  - **Saved** → the "Save this post" action (Functionality #5).
  - **Scheduled Post** → post scheduling at creation (Functionality #1).
  - **Polls** / **Survey** → the "Polls and Survey" post type (Functionality #1).
  - **Intros**, **Advice**, **Recommendation**, **Help** → four of the five "Ask and Offer Help" subtypes named in Functionality #1 (Intro, Recommendation, Kudos, Advice, Help).
  - **Events**, **Career opportunities**, **Company and services** → three of the four "Opportunity" post types named in Functionality #1 (Events, Career opportunities, Company and services, Fundraising initiatives).
  - **Fundraising** → likely the same as Functionality #1's "Fundraising initiatives" Opportunity type; the wording differs slightly ("Fundraising" vs. "Fundraising initiatives") — [NEEDS CONFIRMATION] whether this is the same category under a shortened label or a distinct one.
  - **Updated** → likely relates to edited posts (Functionality #4's Edit Post), but this is not confirmed — [NEEDS CONFIRMATION].
  - **Recent** → likely a default/chronological view rather than a distinct post type — [INFERRED], not confirmed.
- **Discrepancy flagged — [NEEDS CONFIRMATION]:** Functionality #1 names five "Ask and Offer Help" subtypes — Intro, Recommendation, **Kudos**, Advice, Help — but this filter list only names four of them (Intros, Advice, Recommendation, Help). "Kudos" is conspicuously absent. This is recorded as an open discrepancy, not resolved either way: it is UNKNOWN whether Kudos posts are simply not filterable, whether "Kudos" is filed under one of the other listed categories, or whether this is an omission in what was provided.
- **New undocumented concept flagged — [NEEDS CONFIRMATION]:** "Following" does not correspond to any previously documented Feed concept. It implies the existence of a Follow/Subscribe feature (e.g., following other users, communities, or topics) that has not been described anywhere else in this project. This is recorded as a new, currently UNKNOWN dependency (tentatively `module:follow`) rather than assumed to work any particular way.

**14. Permissions**
[INFERRED, with open items]
- Functionality #6's "Filter" permission was already documented as gating "Feed filters" in general terms; this functionality now supplies the concrete list of 15 categories that permission likely gates — [INFERRED link, not explicitly restated by the user this turn].
- Whether keyword search is gated by that same "Filter" permission, by a separate/no permission, is UNKNOWN — [NEEDS CONFIRMATION].
- Community Admin's permission-exemption status for this specific feature was not restated here — [NEEDS CONFIRMATION], see Functionality #6.

**15. API involvement**
UNKNOWN. No endpoint names, query parameters, or response shapes were given — [NEEDS CONFIRMATION].

**16. Data involved**
UNKNOWN in detail. At minimum, implies: a searchable text index over post content, and a way to classify/tag each post by category (post type, pinned/saved state, schedule state, and — for "Following" — a follow/subscription relationship) — [INFERRED, necessary] — exact data model not confirmed — [NEEDS CONFIRMATION].

**17. Notifications**
Not applicable / none described for this functionality — [USER_PROVIDED, by omission].

**18. Dependencies**
[USER_PROVIDED + INFERRED]
- **Functionality #6 (Filter permission)** — this functionality supplies the concrete category list; the permission relationship is otherwise unchanged, pending confirmation.
- **Functionality #5 (Save, Pin)** — "Saved" and "Pinned" filter categories confirm those actions surface as Feed filters, as anticipated when Functionality #5 was documented.
- **Functionality #1 (scheduling, Polls and Survey, Ask and Offer Help subtypes, Opportunity types)** — six of the fifteen categories map to post types/states already named there, with the Kudos-omission discrepancy noted above.
- **Functionality #4 (Edit Post)** — possible link to "Updated," unconfirmed.
- **New, undocumented dependency — "Following"/Follow feature** — no other trace of this concept exists elsewhere in the project; flagged for future documentation as its own module/feature once more information is available.

**19. QA considerations**
[INFERRED]
- Verify keyword search returns posts containing the keyword, and does not return non-matching posts.
- Verify each of the 15 filter categories returns only posts of the corresponding type/state (e.g., Pinned filter shows only pinned posts).
- Verify behavior when a filter/search yields zero results.
- Verify whether keyword search and a category filter can be applied together.
- Verify whether a user without the "Filter" permission (Functionality #6) can still use keyword search, if that permission does not gate search.
- **Flag for product/QA confirmation:** why is "Kudos" absent from this filter list despite being a named Ask-and-Offer-Help subtype in Functionality #1 — is it deliberately non-filterable?
- **Flag for product/QA confirmation:** what is "Following," and does a corresponding Follow/Subscribe feature exist elsewhere in the app?
- Verify whether "Fundraising" (this filter) and "Fundraising initiatives" (Functionality #1's Opportunity type) refer to the same underlying post type.

**20. Automation considerations**
[INFERRED]
- Needs seeded test data covering every filter category (at least one post of each type/state: pinned, saved, scheduled, poll, survey, each Ask-and-Offer-Help subtype, each Opportunity type) to validate filter accuracy.
- Needs a keyword-search test matrix (exact match, partial match, case sensitivity, no-match case) once search behavior is confirmed.
- Automation of the "Following" filter is blocked until the underlying Follow/Subscribe mechanism (if any) is documented.
- Automation of the "Kudos" discrepancy check depends on product confirmation of whether Kudos posts are intentionally excluded from filtering.

---

## Business Rules
See Functionalities [#1](#1-create-post) through [#7](#7-feed-search-and-filter-keyword-search--category-filters) → Business rules.

## Validations
See Functionalities [#1](#1-create-post), [#2](#2-view-post-feed-visibility), [#4](#4-edit-post-delete-post-and-multi-communityspace-post-sharing) → Validations (#3, #5, #6 UNKNOWN).

## Permissions
See Functionalities [#1](#1-create-post), [#2](#2-view-post-feed-visibility), [#4](#4-edit-post-delete-post-and-multi-communityspace-post-sharing), [#5](#5-post-actions-menu-edit-copy-link-save-pin-delete-pin-to-media-centre-report-post), and [#6](#6-feed-engagement-permissions-and-notifications-like-comment-reply-collaborate-share-filter) → Permissions.

## Workflows
See all seven Functionalities → Main flow / Alternative flows.

## APIs
See all seven Functionalities → API involvement — currently UNKNOWN for all.

## Database/Data
See all seven Functionalities → Data involved — currently UNKNOWN for all.

## Notifications
See [Functionality #1 → Notifications](#1-create-post) and [Functionality #6 → Notifications](#6-feed-engagement-permissions-and-notifications-like-comment-reply-collaborate-share-filter) — the latter is the first concrete set of confirmed Feed notification triggers (Like/Comment/Reply/Tag → Email + in-app). Functionalities #2–#5 introduce no confirmed new notifications.

## Integrations
- Named third-party embed providers: YouTube, Vimeo, Loom, Spotify — [USER_PROVIDED].
- AI content-writing assistant — provider UNKNOWN — [NEEDS CONFIRMATION].
- Email/in-app/mobile-push notification delivery — provider UNKNOWN — [NEEDS CONFIRMATION].
- Social media / "networked chat" as external share destinations for Copy Link, including QR code — [USER_PROVIDED], specific platforms unnamed.

## Dependencies
See all seven Functionalities → Dependencies.

## Cross-Module Impact
[USER_PROVIDED + INFERRED] This module now touches other modules/concepts across seven functionalities:
- **Login module** (`login-module.md`) and **Sign Up module** (`signup-module.md`) — unchanged from Functionality #5's cross-reference.
- **Login module** and **Social Login module** — unchanged from Functionality #4's cross-reference.
- **Community Management (new, undocumented)** — Functionality #6 adds four more named permissions (Add Likes, Add/View Comments, Share, Filter) to the still-undocumented Roles and Permissions/Set Permission screen, alongside View Feed (#2) and the post-access scope (#1); Functionality #7 supplies the concrete filter-category list this "Filter" permission likely gates, without adding new permissions of its own.
- **Media Centre (new, undocumented)** — unchanged from Functionality #5.
- **Discover (Functionality #1/#2)** — unchanged; Functionality #6/#7 do not add new Discover impact.
- **Follow/Subscribe feature (new, undocumented — `module:follow`)** — Functionality #7's "Following" filter category implies this feature exists somewhere in the app, but it has no other trace or documentation in this project. Flagged as a new dependency, not assumed to work any particular way.
- **Functionality #1's "Ask and Offer Help" and "Opportunity" post types** — Functionality #7 confirms six of its filter categories map to post types already named there (Intros, Advice, Recommendation, Help, Events, Career opportunities, Company and services, and likely Fundraising/"Fundraising initiatives"), but also surfaces a discrepancy: "Kudos" (a named Ask-and-Offer-Help subtype) is absent from the filter list — see Needs Confirmation.
No specific behavioral changes to Login, Sign Up, or Social Login were introduced by Functionality #7 itself (no new entry point or auth-flow implication was described); the cross-references above are limited to internal Feed concepts and the module's still-undocumented dependencies. None of Community Management, Discover, Space, Top Header/Navigation, Media Centre, or Follow have their own knowledge records in this project yet — [NEEDS CONFIRMATION]. Recommend documenting those next, since all seven Feed functionalities assume behavior from at least one of them.

## QA Considerations
See all seven Functionalities → QA considerations.

## Automation Considerations
See all seven Functionalities → Automation considerations.

## Known Issues
UNKNOWN — none reported yet.

## Unknown Information
- Feed screen's own URL/name (only the login reference link was given).
- Whether "Add" and "Share a Post" are the same control or two distinct controls.
- Full field sets for Polls/Survey, each Opportunity type, and each Ask-and-Offer-Help subtype.
- Whether an empty post (no content, no attachment) is blocked.
- File type/size limits and link-domain validation for attachments.
- All failure/error UI and messages (none described for any of the six functionalities).
- Exact notification trigger events for post creation/approval/edit/delete/sharing/report (Like/Comment/Reply/Tag are now confirmed via Functionality #6; the rest remain UNKNOWN).
- Full role list and default privileges under Roles and Permissions, and how "Post Admin," "Admin User role," "Community Owner," and "Community Admin" relate to one another.
- API/backend details and data model for posts, scheduling, approval workflow, attachments, Feed visibility/pagination, header-feature configuration, multi-destination sharing, saved/pinned posts, reports, likes, comments, and tags.
- Relationship between "Community Management" (this record) and "Community" (referenced by the auth modules).
- Whether the `/login` URL given here and the `/social-login` URL in the Login module are the same or different entry points.
- Whether a post pending 2-Step approval is visible to anyone before approval, or editable while pending.
- How "View Feed" permission, Community Setting visibility, Discover community-visibility scope, and the new Add Likes/Add-View Comments/Share/Filter permissions combine/override each other.
- The Feed's pagination/infinite-scroll mechanism and post ordering.
- The full set of possible values for Discover's "community visibility" setting.
- Whether Remove/Rename of the Feed header item is open to all users or role-gated.
- Whether Remove is a personal (per-user) preference or a community/space-wide state change.
- Whether Remove/Rename/Add applies only to Feed or generically to other header features.
- What "Space" is, and how it relates to "Community" and "Community Management."
- Rename input validation rules (length, empty/duplicate names).
- Whether Admin User role / Community Owner can Edit others' posts (only Delete was stated), and whether they see Edit/Delete on others' posts via this same 3-dot menu.
- Which community is treated as "primary"/"own" for a user who belongs to multiple.
- Whether a copied post link bypasses Discover's "Only community members" visibility restriction.
- What "Media Centre" is, and its relationship to other Feed concepts.
- The Report workflow: reason capture, review process, and outcome.
- Whether Save/Pin are per-user or community/space-wide states.
- Whether "Collaborate" (Functionality #6) is the same mechanism as multi-destination sharing (Functionality #4).
- Whether "Add" and "View" comments are one permission or two.
- Whether mobile Badge notifications also fire for Like/Comment/Reply/Tag.
- Whether the QR code (Functionality #6) encodes the same link as Copy Link (Functionality #5).
- Whether "Who can discover this community" / "Who Can view the Community" (named 2026-08-24, options: Internet Users / Only Community Members) are the same settings as Discover's community-visibility scope and Functionality #2's "Who can view community," or distinct settings with overlapping wording.
- What options "Who can view content" (Functionality #2's second original Community Setting) supports — not restated by the 2026-08-24 update.
- What the "Following" Feed filter category refers to — no Follow/Subscribe feature has been described anywhere else in this project.
- Why "Kudos" (a named Ask-and-Offer-Help subtype in Functionality #1) is absent from Functionality #7's filter category list, which names only Intros/Advice/Recommendation/Help.
- Whether keyword search (Functionality #7) is gated by the same "Filter" permission (Functionality #6) as the category filters, or is ungated/separately gated.
- Whether "Fundraising" (Functionality #7's filter category) and "Fundraising initiatives" (Functionality #1's Opportunity type) are the same category under different wording.
- Whether "Updated" and "Recent" (Functionality #7 filter categories) map to Edit Post (Functionality #4) and a default chronological view, respectively, or to something else.
- Whether keyword search and a category filter can be applied simultaneously, whether multiple categories can be selected at once, and what the empty-results state looks like.

## Needs Confirmation
- Is `https://app.qa.networked.co/login` the same entry point as the Login module's documented `https://app.qa.networked.co/social-login`, a valid alternate, or a discrepancy to fix?
- Are "View Feed" and "Add Post" independently configurable per role, or does one imply the other?
- Is a fully empty post (no text, no attachment) permitted?
- What are the field sets for Polls and Survey, each Opportunity type, and each Ask-and-Offer-Help subtype?
- What is the failure/error behavior across all six functionalities (none was described)?
- Is "Community Management" the same concept as "Community" (referenced in the Login/Sign Up/Social Login records), or a distinct one?
- What are the exact notification trigger events for post creation, approval, edit, delete, and sharing (Like/Comment/Reply/Tag are now confirmed)?
- Is a post pending 2-Step approval visible to anyone (author, admins) while pending, and can it be edited?
- How do "View Feed" permission, Community Setting visibility, Discover's community-visibility scope, and the Add Likes/Add-View Comments/Share/Filter permissions combine when they disagree?
- What is the Feed's pagination/infinite-scroll mechanism and post ordering?
- Can any user Remove/Rename the Feed header item, or is this restricted to certain roles?
- Is removing a feature a per-user preference or a community/space-wide change?
- Does the Rename/Remove/Add mechanism apply generically to other header features, or only to Feed?
- What is "Space," and how does it relate to "Community" and "Community Management"?
- What are the validation rules for renaming a feature?
- Is "Post Admin" a distinct role, or does it just mean "the post's author"? (Functionality #6's "Post Admin should receive the email" is consistent with — but does not explicitly confirm — "Post Admin" meaning "the post's author.")
- Is "Admin User role" the same as Functionality #1's "Community Admin"?
- Is "Community Owner" the same "own community" concept referenced in Login, Sign Up, and Social Login, and is it the same as (or distinct from) "Admin User role"?
- Can Admin User role or Community Owner also Edit others' posts, not just Delete them, and do they see those options via this same 3-dot menu?
- Which community is "primary"/"own" for a user who belongs to more than one?
- Does a copied post link bypass Discover's "Only community members" visibility restriction for an outside visitor?
- What is "Media Centre," and what is the exact permission that gates "Pin to Media Centre"?
- What happens after Report This Post is submitted (reason capture, review process, outcome)?
- Are Save and Pin per-user preferences or community/space-wide states, and can they be undone?
- Is "Collaborate" (Functionality #6) the same mechanism as Functionality #4's multi-destination sharing?
- Is "Add / View Comments" one combined permission or two separate ones?
- Do mobile Badge notifications also fire for Like/Comment/Reply/Tag, alongside Email and in-app?
- Does the QR code encode the same link as Copy Link, or a distinct mechanism?
- Are "Who can discover this community" and "Who Can view the Community" (named 2026-08-24) literally the same settings as Discover's community-visibility scope and Functionality #2's "Who can view community," respectively?
- What options does "Who can view content" support (not restated in the 2026-08-24 update)?
- What is "Following" (Functionality #7), and does a Follow/Subscribe feature exist elsewhere in the app?
- Is "Kudos" deliberately excluded from Feed's filterable categories, filed under a different listed category, or an omission in what was provided?
- Does Functionality #6's "Filter" permission gate keyword search as well as the 15 named category filters, or only the latter?
- Is "Fundraising" (Functionality #7) the same post type as "Fundraising initiatives" (Functionality #1)?
- What do "Updated" and "Recent" (Functionality #7 filter categories) actually filter on?
- Can keyword search and a category filter be combined, can multiple categories be selected at once, and what happens when a filter/search returns no results?
- Confirmation that these functionalities' impact on Login, Sign Up, Social Login, Community Management, Discover, Space, Media Centre, Follow, and Notifications is accurate.

---

## Changelog
- 2026-08-24 — Added Functionality #7: "Feed Search and Filter (Keyword Search + Category Filters)," analyzed across the 20-point framework with VERIFIED/USER_PROVIDED/INFERRED/UNKNOWN/NEEDS CONFIRMATION classification. Documented keyword search and a fixed list of 15 named filter categories (Recent, Pinned, Saved, Scheduled Post, Following, Updated, Polls, Survey, Intros, Advice, Recommendation, Help, Events, Career opportunities, Fundraising, Company and services). Mapped most categories to concepts already documented elsewhere (Pinned/Saved → Functionality #5; Scheduled Post/Polls/Survey/Ask-and-Offer-Help subtypes/Opportunity types → Functionality #1), and cross-referenced Functionality #6's "Filter" permission as the likely (but unconfirmed) gate for these categories. Flagged two significant open items: (1) "Following" is a brand-new, previously undocumented concept with no other trace in the project, implying an undocumented Follow/Subscribe feature (recorded as a new dependency, tentatively `module:follow`); (2) "Kudos" — a named Ask-and-Offer-Help subtype in Functionality #1 — is conspicuously absent from this filter list, which is recorded as an unresolved discrepancy rather than assumed either way. Also flagged a minor wording difference ("Fundraising" here vs. "Fundraising initiatives" in Functionality #1) and left open whether keyword search shares Functionality #6's "Filter" permission. Updated the module's aggregated Business Rules/Workflows/Permissions/Dependencies/Cross-Module Impact/QA Considerations/Automation Considerations/Unknown Information/Needs Confirmation sections to reference all seven functionalities. No cross-file updates to Login, Sign Up, or Social Login were made this turn, since no new entry point or auth-flow implication was described. No test cases generated.
- 2026-08-24 — Updated Functionality #2 ("View Post / Feed Visibility") rather than creating a duplicate: a follow-up description of the same functionality named two specific community-level settings with confirmed option values — "Who can discover this community" and "Who Can view the Community," each offering Internet Users or Only Community Members. These are very likely restatements of settings already documented (Discover's community-visibility scope, and Functionality #2's own "Who can view community"), given the near-identical wording, but this mapping is not explicitly confirmed by the user and is recorded as [NEEDS CONFIRMATION] throughout rather than merged in as settled fact. "Internet Users" is newly confirmed as the non-restrictive option for both settings. The second original setting, "Who can view content," was not restated and remains unclarified. No new functionality number was created, per the instruction to update existing knowledge rather than duplicate it. No test cases generated.
- 2026-08-24 — Added Functionality #6: "Feed Engagement Permissions and Notifications (Like, Comment, Reply, Collaborate, Share, Filter)," analyzed across the 20-point framework with VERIFIED/USER_PROVIDED/INFERRED/UNKNOWN/NEEDS CONFIRMATION classification. Documented four new Feed-specific permissions under Roles and Permissions → Set Permission (Add Likes, Add/View Comments, Share, Filter), with Community Admin exempt from all; Like/Comment/Reply/Tag notification rules (Email + in-app to Post Admin, the original commenter, or the tagged user respectively) — the first concretely confirmed Feed notification triggers in this project; and Collaborate/Share (incl. QR code) engagement actions. Cross-referenced Functionality #4 (possible overlap between "Collaborate" and multi-destination sharing) and Functionality #5 (QR code extends the Copy Link mechanism). Updated the module-level Notifications, Unknown Information, and Needs Confirmation sections to reflect that some — not all — notification triggers are now known. No test cases generated.
- 2026-08-24 — Added Functionality #5: "Post Actions Menu (Edit, Copy Link, Save, Pin, Delete, Pin to Media Centre, Report Post)," analyzed across the 20-point framework with VERIFIED/USER_PROVIDED/INFERRED/UNKNOWN/NEEDS CONFIRMATION classification. Documented: the per-post "3 dots" menu (mirroring Functionality #3's header pattern), ownership-scoped Edit/Delete, universally-available Copy Link/Save/Pin, and permission-gated Pin to Media Centre/Report This Post. Introduced a new undocumented dependency ("Media Centre"). Flagged a new conflict — whether a copied share link bypasses Discover's "Only community members" visibility scope — and confirmed a new alternate entry point into Login and Sign Up (a shared post link offering inline Sign Up/Login), cross-referenced into both of those files. No test cases generated.
- 2026-08-24 — Added Functionality #4: "Edit Post, Delete Post, and Multi-Community/Space Post Sharing," analyzed across the 20-point framework with VERIFIED/USER_PROVIDED/INFERRED/UNKNOWN/NEEDS CONFIRMATION classification. Documented: multi-destination post sharing (own community, Spaces, other communities) available at both Create and Edit time; the Discover toggle now confirmed available at Edit time as well as Create time; Edit restricted to "Post Admin" (own post); and a Delete role hierarchy (Post Admin: own only; Admin User role and Community Owner: own and others'). Flagged significant role-terminology ambiguity ("Post Admin" vs. Functionality #1's "Community Admin" vs. new "Admin User role" and "Community Owner") and the asymmetry that only the author can Edit while Admin/Owner can only Delete others' posts. Cross-referenced `login-module.md` and `social-login-module.md`, since this functionality confirms multi-community membership is possible — an open question in both those records. No test cases generated.
- 2026-08-24 — Added Functionality #3: "Rename and Remove Feed (Header Feature Management)," analyzed across the 20-point framework with VERIFIED/USER_PROVIDED/INFERRED/UNKNOWN/NEEDS CONFIRMATION classification. Documented: hover-triggered 3-dot menu on the Top Header Section exposing Rename/Remove for Feed; Admin-only restoration via Community Management → Add/Remove Feature; and rename scoping to Community level, Space level, or both via a checkbox. Introduced two new undocumented concepts to the project — "Space" and "Top Header Section/Navigation" — and flagged a significant open question: no permission gate was described for the general-user Remove/Rename action, unlike the explicit role gating already documented for Create Post and View Post. Also flagged that this mechanism may be generic to header features rather than Feed-specific, given the Admin control's generic naming. No test cases generated.
- 2026-08-24 — Added Functionality #2: "View Post (Feed Visibility)," analyzed across the 20-point framework with VERIFIED/USER_PROVIDED/INFERRED/UNKNOWN/NEEDS CONFIRMATION classification. Documented: the "View Feed" checkbox under Roles and Permissions → Set Permission; a new "Community Setting" sub-area (Who can view community / Who can view content) gating logged-in vs. logged-out visibility; Discover's "community visibility" scope ("Only community members") gating outside-of-community access; and the top-to-bottom Feed scroll behavior. Cross-referenced Functionality #1 (a post must be created/approved before it can be viewed) and updated Cross-Module Impact, Unknown Information, and Needs Confirmation to reflect the expanded Community Management and Discover scope. Flagged as open how the three visibility layers (role permission, Community Setting, Discover scope) combine when they disagree, and whether a pending-approval post is visible to anyone. No test cases generated.
- 2026-08-24 — Added Functionality #1: "Create Post," analyzed across the 20-point framework with VERIFIED/USER_PROVIDED/INFERRED/UNKNOWN/NEEDS CONFIRMATION classification. Documented: multi-format post composition (manual/AI-assisted text, Rich Text formatting, image/video/file/link/emoji/Spotify attachments), scheduling, alternate post types via "3 dots" (Ask and Offer Help, Polls and Survey, 4 opportunity types), conditional Discover cross-posting, Community-Admin-unrestricted posting, Admin-configurable post-access scope and 2-step approval, and role/recipient-configurable notifications. Identified cross-module impact on Login (URL discrepancy: `/login` vs. previously documented `/social-login`), and on three newly-referenced, still-undocumented dependencies: Community Management, Discover, and the notification system. Recorded the QA reference test account and login link as QA/automation context, not as business rules. No test cases generated.
- 2026-08-24 — Record created. Module registered as "Feed" per user's introduction — [USER_PROVIDED]. No functionality details given yet. (See above entries for the two documented functionalities.)
