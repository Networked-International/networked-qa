# Knowledge Record: Login Module

> Status: **Draft — information gathering in progress.**
> Application under test: https://app.qa.networked.co/
> Entry point observed for this functionality: https://app.qa.networked.co/social-login
> Last updated: 2026-08-24
>
> Legend: **VERIFIED** = confirmed by direct observation/testing of the app · **USER_PROVIDED** = stated directly by the user · **INFERRED** = logically implied by what was stated, not stated outright · **UNKNOWN** = not yet available · **NEEDS CONFIRMATION** = an open question to resolve with the user.
>
> **Relocated 2026-08-25:** this record originally lived at `C:\networked-qa\modules\login-module.md`. It has been moved into `docs/modules/` unchanged (only same-folder cross-file links were corrected) as part of unifying this feature-testing track with the Community Management architecture track — see `../../CLAUDE.md` and `../README.md`.

---

## Module Overview
- **Module Name:** Login — [USER_PROVIDED]
- **Application URL (QA):** https://app.qa.networked.co/social-login — [USER_PROVIDED]
- **Relationship to Social Login and Sign Up modules:** Reached from the *same* landing page (`/social-login`) via **"Continue with Email"**, which reveals a **Login / Sign up** tab pair. This record covers the **Login** tab. The **Sign up** tab is documented separately in `signup-module.md`, and the third-party-provider buttons on the same landing page are documented in `social-login-module.md` — [USER_PROVIDED]. This module also **resolves a dependency both of those records had flagged as undocumented** ("Login/Authentication module") — see [Cross-Module Impact](#cross-module-impact).
- **Functionalities documented so far:** 1 — "Email/Password Login" (see [Functionalities](#functionalities))
- Everything else about this module (full scope, all screens, all functionalities beyond this one) is UNKNOWN — not yet provided.

## Purpose
[INFERRED, based on Functionality #1 only] To let an existing, already-registered user authenticate with their email and password and be returned to the community they already belong to. Module-wide purpose beyond this one functionality is UNKNOWN.

## Users/Roles
[USER_PROVIDED, partial] The flow addresses an **existing user** who already holds an account and (per the stated success behavior) already has "their own" community. Specific role names, permission levels, or role hierarchy are UNKNOWN — [NEEDS CONFIRMATION].

## Entry Points
- https://app.qa.networked.co/social-login — [USER_PROVIDED]
- On that page, a **"Continue with Email"** button — [USER_PROVIDED]
- Clicking it reveals two tabs: **Login** and **Sign up** — [USER_PROVIDED]
- This record covers the **Login** tab specifically.
Whether there are other entry points into Login (e.g. a direct `/login` URL, a "session expired" redirect, a link from a marketing site) is UNKNOWN — [NEEDS CONFIRMATION]. **Update (2026-08-24):** `feed-module.md`'s "Post Actions Menu" functionality confirms one such alternate entry point — a copied Feed post link, opened by a logged-out visitor, offers Sign Up/Login inline. This is USER_PROVIDED for that specific path; other entry points remain unconfirmed.

## Main Screens
1. Landing screen at `/social-login` with social-provider buttons + "Continue with Email" button — [USER_PROVIDED, per this record and the Social Login/Sign Up module records]
2. Login / Sign up tabbed screen (shown after clicking "Continue with Email") — [USER_PROVIDED]
3. Login tab: Email, Password fields + submit control — [USER_PROVIDED]
4. Post-login destination: the user's own community — [USER_PROVIDED]
Exact screen names/titles as shown in the UI are UNKNOWN — [NEEDS CONFIRMATION].

## Features
[USER_PROVIDED] Email/password authentication for existing users, with a post-login redirect into the user's own community.

## Functionalities

### 1. Email/Password Login

**1. Functionality name**
Email/Password Login — [USER_PROVIDED] (name derived directly from the described behavior; not a name given verbatim by the user)

**2. Purpose**
[INFERRED] Allow a user who already has a registered, presumably-verified account to authenticate with email and password, and return them to the community they already belong to.

**3. Actor/User**
- Existing user (already has an account) — [USER_PROVIDED]
- The system itself, as the authenticator validating credentials — [INFERRED]

**4. Preconditions**
- User has navigated to https://app.qa.networked.co/social-login and clicked "Continue with Email" — [USER_PROVIDED]
- User has selected the **Login** tab (as opposed to Sign up) — [USER_PROVIDED]
- User already holds a valid, existing account with a set email/password credential — [USER_PROVIDED] (implied by "valid credentials")
- User already belongs to ("owns") a community, since success routes them there — [INFERRED from stated success behavior]
- Whether the account's email must already be verified before Login will succeed (per the verification gate described in the Sign Up module) is UNKNOWN — [NEEDS CONFIRMATION]

**5. Trigger**
User fills in Email and Password on the Login tab and submits — [USER_PROVIDED]. The exact label of the submit control is UNKNOWN — [NEEDS CONFIRMATION]. (Note: the Sign Up module's record flagged its own submit button as apparently labeled "Login," which raises the same open question here — is there a dedicated, distinctly-labeled submit control for this tab, or is the labeling shared/reused between tabs?)

**6. Main flow**
[USER_PROVIDED]
1. User opens https://app.qa.networked.co/social-login.
2. User clicks "Continue with Email."
3. Two tabs appear: Login and Sign up.
4. User selects the Login tab.
5. User enters Email and Password.
6. User submits valid credentials.
7. System authenticates the user.
8. User lands on their own community.

**7. Alternative flows**
UNKNOWN — none described this time. Open questions — [NEEDS CONFIRMATION]:
- Invalid email/password combination (wrong password, unregistered email).
- Login attempted before the account's email has been verified (see Sign Up module's own open question on this).
- Empty/missing fields submitted.
- Malformed email format.
- Account lockout after repeated failed attempts, if any.
- "Forgot password" — does this screen offer one, and is it in scope of this functionality?
- User belongs to more than one community — which one is "their own" for landing purposes? **Update (2026-08-24):** `feed-module.md`'s "Edit Post, Delete Post, and Multi-Community/Space Post Sharing" functionality confirms a user CAN belong to multiple communities simultaneously (a post can be shared to "other communities which all user part of"). This confirms multi-community membership is possible but does not resolve which community is treated as "own" for login-landing purposes — still [NEEDS CONFIRMATION].
- User belongs to zero communities (e.g., account exists but never completed community creation) — what happens?

**8. Success behavior**
[USER_PROVIDED]
- Credentials are authenticated.
- User lands on their own community.
What the user sees at intermediate steps (loading state, success banner) is UNKNOWN — [NEEDS CONFIRMATION].

**9. Failure behavior**
UNKNOWN — not described at all. No error message, error UI, or blocking behavior for invalid credentials was provided — [NEEDS CONFIRMATION].

**10. UI behavior**
[USER_PROVIDED, partial]
- Login tab (one of two tabs, alongside Sign up) shown after "Continue with Email."
- Login tab shows exactly 2 input fields: Email and Password.
Field-level UI details (password masking/show-hide toggle, "remember me," "forgot password" link, inline validation messages, disabled-until-valid submit button) are UNKNOWN — [NEEDS CONFIRMATION].

**11. Fields involved**
- Email — [USER_PROVIDED]
- Password — [USER_PROVIDED]
No other fields (e.g. "remember me" checkbox) were mentioned — absence should not be read as confirmation none exist — [NEEDS CONFIRMATION].

**12. Validations**
- Credentials must be valid to succeed — [USER_PROVIDED], but the specific validation mechanics are not described:
  - Email format validation — [INFERRED, standard practice, not explicitly stated]
  - Required-field validation (Email and Password both mandatory) — [INFERRED, standard practice, not explicitly stated]
  - Credential-matching logic (hash comparison, case sensitivity of email, etc.) — UNKNOWN — [NEEDS CONFIRMATION]
  - Whether email-verification status gates login — UNKNOWN — [NEEDS CONFIRMATION]

**13. Business rules**
[USER_PROVIDED]
- A user who submits valid credentials must be routed to their own community on success.
Whether "own community" means a community the user created/owns (an Owner-type relationship) versus any community they are simply a member of is UNKNOWN — [NEEDS CONFIRMATION]. Whether unverified accounts are blocked from logging in here (mirroring the rule stated in the Sign Up module) is UNKNOWN — [NEEDS CONFIRMATION].

**14. Permissions**
UNKNOWN. What role/permission level the user holds once landed in "their own community" is not stated — [NEEDS CONFIRMATION].

**15. API involvement**
UNKNOWN. No endpoint names, request/response shapes, or session/auth token handling were given — [NEEDS CONFIRMATION].

**16. Data involved**
UNKNOWN in detail. At minimum, a stored email/password credential must be checked, and some session/auth token must be issued on success — [INFERRED, necessary for the described behavior] — exact data model is not confirmed — [NEEDS CONFIRMATION].

**17. Notifications**
UNKNOWN. No notification (e.g. "new login" alert, security email) was described for this functionality — [NEEDS CONFIRMATION].

**18. Dependencies**
[INFERRED, not confirmed]
- **Sign Up module** — accounts authenticated here are the same accounts created via the Sign Up tab's email/password registration flow (`signup-module.md`); this module is the "Login tab" that record already referenced as a dependency but had not yet documented.
- **Social Login module** — shares the same landing page/URL (`/social-login`) and the same tab surface; the Social Login module's "existing user" branch also results in landing on the user's community, though whether it routes through this same Login mechanism or bypasses it entirely is UNKNOWN — [NEEDS CONFIRMATION].
- **Community module** — the destination ("own community") after successful login; not yet separately documented.
- **Session/Auth token handling** — required to keep the user logged in after this step; not yet separately documented.
These are logical dependencies based on the described behavior, not explicitly confirmed — [NEEDS CONFIRMATION].

**19. QA considerations**
[INFERRED]
- Verify successful login with valid, verified credentials lands the user on their own community.
- Verify failure behavior for invalid email, invalid password, and unregistered email (currently entirely unknown).
- Verify whether an unverified account (per the Sign Up module's verification gate) can or cannot log in here, and what message is shown if blocked.
- Verify empty-field submission and malformed email format handling.
- Verify behavior for a user who belongs to multiple communities, or to none.
- Confirm whether account lockout / rate limiting exists after repeated failed attempts.
- Confirm whether a "forgot password" path exists from this screen and, if so, whether it belongs to this functionality or a separate one.
- **Flag for product/dev confirmation:** the Sign Up module's submit button was described as labeled "Login" — confirm this Login tab's own submit control has a distinct, unambiguous label so automation and manual testers can reliably distinguish the two tabs' submit actions.

**20. Automation considerations**
[INFERRED]
- Needs at least one reliable, seeded "valid" test account (verified email, known password, known community) to test the success path.
- Needs a stable selector/URL for "own community" to assert success, not yet known.
- Locators for the Login tab and its submit control should not assume a unique label until the button-labeling ambiguity (shared with the Sign Up module) is resolved.
- Negative-path automation (invalid credentials, unverified account, lockout) is blocked until the corresponding error UI/messages are confirmed.
- If Social Login's "existing user" branch turns out to reuse this same authentication path, test accounts and success assertions could potentially be shared between the two modules — worth confirming before building separate fixtures.

---

## Business Rules
See [Functionality #1 → Business rules](#1-emailpassword-login). No module-level business rules beyond this functionality have been provided.

## Validations
See [Functionality #1 → Validations](#1-emailpassword-login).

## Permissions
See [Functionality #1 → Permissions](#1-emailpassword-login) — currently UNKNOWN.

## Workflows
See [Functionality #1 → Main flow / Alternative flows](#1-emailpassword-login).

## APIs
See [Functionality #1 → API involvement](#1-emailpassword-login) — currently UNKNOWN.

## Database/Data
See [Functionality #1 → Data involved](#1-emailpassword-login) — currently UNKNOWN.

## Notifications
See [Functionality #1 → Notifications](#1-emailpassword-login) — currently UNKNOWN.

## Integrations
None described. UNKNOWN whether any third-party auth/session service (beyond this app's own backend) is involved — [NEEDS CONFIRMATION].

## Dependencies
See [Functionality #1 → Dependencies](#1-emailpassword-login).

## Cross-Module Impact
[USER_PROVIDED + INFERRED] This functionality touches modules beyond Login itself, and also **fills in a gap both existing module records had already flagged**:
- **Sign Up module** (`signup-module.md`) — that record's Dependencies section listed "Login/Authentication module — the Login tab lives on the same screen... not separately documented yet." This record is that documentation. It also shares the same landing screen/URL (`/social-login`) and tab surface.
- **Social Login module** (`social-login-module.md`) — that record's Dependencies section listed "The Login/Authentication flow — this is an alternate sign-in path, likely shares session handling," also previously undocumented. Whether Social Login's existing-user redirect actually routes through this Login functionality's backend, or is a fully separate path that merely produces a similar outcome, is UNKNOWN — [NEEDS CONFIRMATION].
- **Community module** — successful login lands the user on their own community; not yet separately documented.
None of Community or Session/Auth-token handling have their own knowledge records in this project yet — [NEEDS CONFIRMATION]. Recommend documenting those next.

## QA Considerations
See [Functionality #1 → QA considerations](#1-emailpassword-login).

## Automation Considerations
See [Functionality #1 → Automation considerations](#1-emailpassword-login).

## Known Issues
UNKNOWN.

## Unknown Information
- Exact label of the Login tab's submit control.
- Failure/error UI and messages for invalid credentials, unverified account, empty fields, malformed email.
- Whether email verification (per the Sign Up module) gates login here.
- Whether "own community" means Owner-type relationship or plain membership, and what happens with multiple/zero communities.
- API/backend details and data model for authentication and session handling.
- Whether a "forgot password" path exists from this screen.
- Whether Social Login's existing-user branch shares this same authentication mechanism.

## Needs Confirmation
- Exact label of the Login tab's submit button (ties into the same ambiguity flagged for the Sign Up tab's button).
- Does login require a verified email (per the Sign Up module's verification rule), and if attempted before verification, what happens?
- What does "own community" mean precisely, and what happens if the user has multiple communities or none? Multi-community membership itself is now confirmed possible per `feed-module.md` (2026-08-24) — the open question is narrowed to which community is "own" for landing purposes.
- What is the failure behavior/error messaging for invalid credentials?
- Is there a "forgot password" flow, and is it part of this functionality or separate?
- Does the Social Login module's "existing user" success path reuse this Login mechanism, or is it independent?
- Confirmation that this functionality's impact on Sign Up, Social Login, and Community modules is accurate.

---

## Changelog
- 2026-08-24 — Cross-referenced `feed-module.md`'s "Post Actions Menu" functionality, which confirms a copied Feed post link is a valid alternate entry point offering inline Sign Up/Login to a logged-out visitor. Partially answers (does not fully close) the existing "other entry points" open question. No content deleted or otherwise changed.
- 2026-08-24 — Cross-referenced `feed-module.md`'s "Edit Post, Delete Post, and Multi-Community/Space Post Sharing" functionality, which confirms a user can belong to multiple communities simultaneously. This narrows (but does not resolve) the existing open question about which community is treated as "own" for Login's landing behavior. No content deleted or otherwise changed.
- 2026-08-24 — Record created. Added Functionality #1: "Email/Password Login," analyzed across the 20-point framework with VERIFIED/USER_PROVIDED/INFERRED/UNKNOWN/NEEDS CONFIRMATION classification. Identified this module as the previously-undocumented "Login/Authentication module" dependency flagged by both `signup-module.md` and `social-login-module.md`; cross-linked both. Flagged the Login tab's submit-button label and the email-verification gate as open questions. No test cases generated.
