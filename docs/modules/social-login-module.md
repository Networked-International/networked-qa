# Knowledge Record: Social Login Module

> Status: **Draft — information gathering in progress.**
> Application under test: https://app.qa.networked.co/
> Last updated: 2026-08-24
>
> Legend: **VERIFIED** = confirmed by direct observation/testing of the app · **USER_PROVIDED** = stated directly by the user · **INFERRED** = logically implied by what was stated, not stated outright · **UNKNOWN** = not yet available · **NEEDS CONFIRMATION** = an open question to resolve with the user.
>
> **Relocated 2026-08-25:** this record originally lived at `C:\networked-qa\modules\social-login-module.md`. It has been moved into `docs/modules/` unchanged (only same-folder cross-file links were corrected) as part of unifying this feature-testing track with the Community Management architecture track — see `../../CLAUDE.md` and `../README.md`.

---

## Module Overview
- **Module Name:** Social Login — [USER_PROVIDED]
- **Application URL (QA):** https://app.qa.networked.co/ — [USER_PROVIDED]
- **Functionalities documented so far:** 1 — "Social Login Sign-Up / Sign-In via Third-Party Provider" (see [Functionalities](#functionalities))
- Everything else about this module (full scope, all screens, all functionalities) is UNKNOWN — not yet provided.

## Purpose
[INFERRED, based on Functionality #1 only] To let a user authenticate using an existing third-party social/identity account instead of (or alongside) a native signup/login form. For a new user this doubles as account + community creation; for an existing user it acts as a fast sign-in into the community they already belong to.
Module-wide purpose beyond this one functionality is UNKNOWN.

## Users/Roles
[USER_PROVIDED, partial] Two user states are referenced: **New user** and **Existing user** (a user who is already part of a community).
Specific role names, permission levels, or role hierarchy are UNKNOWN — [NEEDS CONFIRMATION].

## Entry Points
UNKNOWN which screen(s) host the social login buttons (login page, signup page, both, account settings, etc.) — [NEEDS CONFIRMATION].
Application base URL is known: https://app.qa.networked.co/ — [USER_PROVIDED].
**Update (2026-08-24) — [USER_PROVIDED, via the new Sign Up module record]:** The landing page at https://app.qa.networked.co/social-login also carries a **"Continue with Email"** button, which is the entry point into a separate, now-documented email-based Sign Up / Login flow — see `signup-module.md`. This confirms `/social-login` is a shared landing screen for both social-provider auth and email-based auth. Exact placement/order of the social buttons relative to "Continue with Email" is still UNKNOWN — [NEEDS CONFIRMATION].

## Main Screens
UNKNOWN

## Features
[USER_PROVIDED, partial] Multiple social login buttons are present (more than one, since "all social login buttons" is plural). Number of buttons, which providers they represent (e.g. Google, Facebook, Apple, LinkedIn), and their exact placement are UNKNOWN — [NEEDS CONFIRMATION].

## Functionalities

### 1. Social Login Sign-Up / Sign-In via Third-Party Provider

**1. Functionality name**
Social Login Sign-Up / Sign-In via Third-Party Provider — [USER_PROVIDED] (name derived directly from the described behavior)

**2. Purpose**
[INFERRED] Allow account access/creation through a third-party identity provider instead of a native form, branching into either account+community creation (new user) or direct access to an existing community (existing user).

**3. Actor/User**
- New user — [USER_PROVIDED]
- Existing user (already part of a community) — [USER_PROVIDED]

**4. Preconditions**
- Social login button(s) are visible and enabled on the relevant screen — [USER_PROVIDED, implied]
- User holds a valid account with the chosen third-party provider — [INFERRED] (standard requirement for third-party login, not explicitly stated)
- Which screen(s) this precondition applies to — UNKNOWN — [NEEDS CONFIRMATION]
- System must have a way to determine "new" vs "existing" user (e.g. match by email or provider ID) — [INFERRED necessity]; the actual matching mechanism is UNKNOWN — [NEEDS CONFIRMATION]

**5. Trigger**
User clicks a social login button — [USER_PROVIDED]

**6. Main flow**
[USER_PROVIDED]
1. User is shown one or more social login buttons; all must be clickable.
2. User clicks a social login button.
3. App redirects the user to that provider's website.
4. User enters their social login credentials on the provider's site.
5. Branch based on user status:
   - **New user:** user is allowed to sign up, and creates their own community.
   - **Existing user:** user is redirected to the community they are already part of.

**7. Alternative flows**
UNKNOWN — none described. Open questions — [NEEDS CONFIRMATION]:
- User cancels or denies permission on the provider's consent screen.
- Credentials rejected by the provider (wrong password, locked account, etc.).
- Provider site is unreachable/times out.
- Existing user belongs to more than one community — which one do they land on? **Update (2026-08-24):** `feed-module.md`'s "Edit Post, Delete Post, and Multi-Community/Space Post Sharing" functionality confirms a user CAN belong to multiple communities simultaneously (a post can be shared to "other communities which all user part of"). This confirms multi-community membership is possible but does not resolve which community Social Login's existing-user branch lands on — still [NEEDS CONFIRMATION].
- Existing user belongs to zero communities — what happens?
- Social account's email matches an existing *non-social* (traditionally registered) account — is it linked, blocked, or treated as new?

**8. Success behavior**
[USER_PROVIDED, partial]
- New user: signed up + own community created.
- Existing user: redirected to their own community.
What the user actually sees on success (confirmation message, dashboard, onboarding screen) is UNKNOWN — [NEEDS CONFIRMATION].

**9. Failure behavior**
UNKNOWN — not described at all — [NEEDS CONFIRMATION].

**10. UI behavior**
[USER_PROVIDED, partial] All social login buttons must be clickable (i.e., enabled, not disabled/greyed out).
Button layout, icons/branding per provider, loading/redirect indicator, and error-state UI are UNKNOWN — [NEEDS CONFIRMATION].

**11. Fields involved**
UNKNOWN. No in-app fields were specified; credential fields are on the third-party provider's page and outside this app's control. Whether the app additionally prompts for a community name or other info for a new user is UNKNOWN — [NEEDS CONFIRMATION].

**12. Validations**
UNKNOWN. No app-side validation was described. Credential validation is presumably performed by the provider itself — [INFERRED, standard OAuth behavior] — not confirmed for this specific integration.

**13. Business rules**
[USER_PROVIDED]
- A new user authenticating via social login is permitted to sign up and create their own community.
- An existing user authenticating via social login is redirected to the community they already belong to (not offered a new one).
Open items — [NEEDS CONFIRMATION]: exact definition of "new" vs "existing"; behavior when an existing user has multiple or zero communities.

**14. Permissions**
UNKNOWN. The role granted to a new user who creates a community (e.g., Owner/Admin) is not stated — [NEEDS CONFIRMATION].

**15. API involvement**
UNKNOWN. No API/endpoint names, OAuth provider(s), scopes, or callback URL structure were given — [NEEDS CONFIRMATION].

**16. Data involved**
UNKNOWN. What profile data is retrieved from the provider (name, email, avatar, provider user ID) and what gets persisted (user record, community record) is not specified — [NEEDS CONFIRMATION].

**17. Notifications**
UNKNOWN. Not stated whether a welcome email, confirmation, or in-app notification fires after sign-up or community creation — [NEEDS CONFIRMATION].

**18. Dependencies**
[INFERRED, not confirmed]
- Third-party OAuth/social identity provider(s) — name(s) UNKNOWN.
- The Community feature (community is created for new users; existing users are routed into one).
- The Signup / account-creation flow (this is an alternate path into account creation). Documented: `signup-module.md`.
- The Login flow (this is an alternate sign-in path; likely shares session handling). **Now documented: `login-module.md`** (added 2026-08-24, covers "Email/Password Login"). Whether the existing-user branch here actually routes through that same Login mechanism, or is fully independent, is UNKNOWN — [NEEDS CONFIRMATION].
These are logical dependencies based on the described behavior, not explicitly confirmed — [NEEDS CONFIRMATION].

**19. QA considerations**
[INFERRED]
- Need dedicated test accounts per social provider (providers not yet named).
- Verify new-vs-existing-user detection, including edge cases (same email across providers, or vs. a traditional account).
- Verify community auto-creation for new users (naming, ownership, uniqueness, duplicate prevention).
- Verify existing users land on the correct community when more than one exists.
- Verify redirect/callback correctly returns to https://app.qa.networked.co/ in the QA environment.
- Test cancel/deny flows on the provider's own consent screen.
- Confirm this app never captures/stores the provider credentials itself (should be handled entirely on the provider's page).

**20. Automation considerations**
[INFERRED]
- Full UI automation through a real third-party login page is typically unreliable (CAPTCHA, 2FA, provider-side DOM changes) and may violate provider terms — likely needs mocked/stubbed provider responses or provider-supported test accounts.
- Backend/API-level automation of the "new vs existing user" branching logic can likely be tested independently of the provider's UI.
- Button presence/clickability is straightforward to automate at the UI level once entry-point screen(s) are confirmed.
- Reliable, reusable test accounts are needed: one guaranteed "new" identity and one guaranteed "existing" identity tied to a known community — neither exists yet in this record.

---

## Business Rules
See [Functionality #1 → Business rules](#1-social-login-sign-up--sign-in-via-third-party-provider). No module-level business rules beyond this functionality have been provided.

## Validations
See [Functionality #1 → Validations](#1-social-login-sign-up--sign-in-via-third-party-provider) — currently UNKNOWN.

## Permissions
See [Functionality #1 → Permissions](#1-social-login-sign-up--sign-in-via-third-party-provider) — currently UNKNOWN.

## Workflows
See [Functionality #1 → Main flow / Alternative flows](#1-social-login-sign-up--sign-in-via-third-party-provider).

## APIs
See [Functionality #1 → API involvement](#1-social-login-sign-up--sign-in-via-third-party-provider) — currently UNKNOWN.

## Database/Data
See [Functionality #1 → Data involved](#1-social-login-sign-up--sign-in-via-third-party-provider) — currently UNKNOWN.

## Notifications
See [Functionality #1 → Notifications](#1-social-login-sign-up--sign-in-via-third-party-provider) — currently UNKNOWN.

## Integrations
UNKNOWN which social/identity providers (e.g. Google, Facebook, Apple) are involved — not assuming until confirmed — [NEEDS CONFIRMATION].

## Dependencies
See [Functionality #1 → Dependencies](#1-social-login-sign-up--sign-in-via-third-party-provider).

## Cross-Module Impact
[INFERRED from Functionality #1, not confirmed] This functionality appears to touch modules beyond Social Login itself:
- **Sign Up module** — social login is an alternate path to create an account. **This module now has its own knowledge record: `signup-module.md`** (added 2026-08-24), documenting the email-based Sign Up flow reached via "Continue with Email" on this same `/social-login` landing page.
- **Community module** — a community is auto-created for new users; existing users are routed to a community they belong to. The Sign Up module record confirms a similar Community-landing behavior (first login after signup → "Create Community" section), though whether both paths land on the same Community feature/screen is unconfirmed.
- **Login module** — social login is an alternate sign-in path, likely sharing session/auth mechanics with native login. **This module now has its own knowledge record: `login-module.md`** (added 2026-08-24), which flags as unconfirmed whether this existing-user branch reuses that same authentication mechanism.
- **Notifications module (possible)** — unconfirmed whether account/community creation triggers any notification. (The Sign Up module confirms a verification email is sent in *that* flow; unconfirmed whether Social Login triggers any notification of its own.)
Community and Notifications still have no dedicated knowledge records in this project — [NEEDS CONFIRMATION]. Recommend documenting those next, since this functionality assumes behavior from both.

## QA Considerations
See [Functionality #1 → QA considerations](#1-social-login-sign-up--sign-in-via-third-party-provider).

## Automation Considerations
See [Functionality #1 → Automation considerations](#1-social-login-sign-up--sign-in-via-third-party-provider).

## Known Issues
UNKNOWN

## Unknown Information
- Which screens the social login buttons appear on.
- Which social/identity providers are supported.
- Failure/error handling for the entire flow.
- Fields, validations, and UI states beyond "buttons must be clickable."
- API/backend details and data model.
- Notifications, if any.
- Permissions/role granted to a new user who creates a community.
- Behavior for existing users with multiple or zero communities.

## Needs Confirmation
- Relationship between "Social Login" and the "Sign Up module" — **partially resolved (2026-08-24):** both are reached from the same `/social-login` landing page (social buttons vs. "Continue with Email"), so they are related-but-distinct flows on one screen. Still unconfirmed: whether they share one backend account/email-uniqueness pool, and whether both funnel into the same Community-landing behavior.
- Which social/identity providers are supported.
- Which screen(s)/flow(s) surface the social login buttons.
- How the system determines "new" vs "existing" user.
- What happens when an existing user belongs to multiple communities, or to none. Multi-community membership itself is now confirmed possible per `feed-module.md` (2026-08-24) — the open question is narrowed to which community an existing user lands on.
- What happens on failure/cancel/denial during the provider flow.
- Whether account/community creation triggers any notification.
- What role/permission a new user gets when their community is auto-created.
- Confirmation that this functionality's impact on the Signup, Community, and Login modules is accurate.

---

## Changelog
- 2026-08-24 — Cross-referenced `feed-module.md`'s "Edit Post, Delete Post, and Multi-Community/Space Post Sharing" functionality, which confirms a user can belong to multiple communities simultaneously. This narrows (but does not resolve) the existing open question about which community an existing user lands on. No content deleted or otherwise changed.
- 2026-08-24 — Cross-linked the new **Login module** (`login-module.md`), created after the user described the Login tab's Email/Password flow on this same `/social-login` landing page. Updated Dependencies and Cross-Module Impact to point to that record instead of listing "Login/Authentication" as undocumented; flagged as open whether the existing-user branch here reuses that same mechanism.
- 2026-08-24 — Cross-linked the new **Sign Up module** (`signup-module.md`), created after the user described the email-based Sign Up flow reached via a "Continue with Email" button on this same `/social-login` landing page. Updated Entry Points, Cross-Module Impact, and Needs Confirmation to reflect the shared landing screen; partially resolved the open question about the Social Login ↔ Signup module relationship.
- 2026-08-24 — Added Functionality #1: "Social Login Sign-Up / Sign-In via Third-Party Provider," analyzed across the 20-point framework with VERIFIED/USER_PROVIDED/INFERRED/UNKNOWN/NEEDS CONFIRMATION classification. Identified likely cross-module impact on Signup, Community, and Login/Authentication modules (none yet documented). Updated Purpose, Users/Roles, Features, and Unknown Information/Needs Confirmation accordingly. No test cases generated.
- 2026-08-24 — Record created. Module confirmed as "Social Login" (distinct entry point from initial "Signup module" mention, per user confirmation). No functionality details provided yet.
