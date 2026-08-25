# Knowledge Record: Sign Up Module

> Status: **Draft — information gathering in progress.**
> Application under test: https://app.qa.networked.co/
> Entry point observed for this functionality: https://app.qa.networked.co/social-login
> Last updated: 2026-08-24
>
> Legend: **VERIFIED** = confirmed by direct observation/testing of the app · **USER_PROVIDED** = stated directly by the user · **INFERRED** = logically implied by what was stated, not stated outright · **UNKNOWN** = not yet available · **NEEDS CONFIRMATION** = an open question to resolve with the user.
>
> **Relocated 2026-08-25:** this record originally lived at `C:\networked-qa\modules\signup-module.md`. It has been moved into `docs/modules/` unchanged (only same-folder cross-file links were corrected) as part of unifying this feature-testing track with the Community Management architecture track — see `../../CLAUDE.md` and `../README.md`.

---

## Module Overview
- **Module Name:** Sign Up — [USER_PROVIDED]
- **Application URL (QA):** https://app.qa.networked.co/social-login — [USER_PROVIDED]
- **Relationship to Social Login module:** The Sign Up flow is reached from the *same* landing page as the Social Login module (`/social-login`), via a **"Continue with Email"** button, as an alternative to the social-provider buttons — [USER_PROVIDED]. See [[Cross-Module Impact]] and the reciprocal note added to `social-login-module.md`.
- **Functionalities documented so far:** 1 — "Email Sign-Up, Verification & First Login" (see [Functionalities](#functionalities))
- Everything else about this module (full scope, all screens, all functionalities beyond this one) is UNKNOWN — not yet provided.

## Purpose
[INFERRED, based on Functionality #1 only] To let a new user create a native (email + password) account, prove ownership of the email address via a verification step, and then log in to reach the community-creation part of onboarding. Module-wide purpose beyond this one functionality is UNKNOWN.

## Users/Roles
[USER_PROVIDED, partial] The flow addresses a **new user** creating an account for the first time. It also implicitly involves an **existing user** case, since a duplicate/existing email must be rejected at signup, and a **Login tab** exists alongside Sign up on the same screen (login of existing users is a related but separate functionality — not detailed here).
Specific role names, permission levels, or role hierarchy are UNKNOWN — [NEEDS CONFIRMATION].

## Entry Points
- https://app.qa.networked.co/social-login — [USER_PROVIDED]
- On that page, a **"Continue with Email"** button — [USER_PROVIDED]
- Clicking it reveals two tabs: **Login** and **Sign up** — [USER_PROVIDED]
Whether there are other entry points into Sign Up (e.g. an "invite" link, a direct `/signup` URL) is UNKNOWN — [NEEDS CONFIRMATION]. **Update (2026-08-24):** `feed-module.md`'s "Post Actions Menu" functionality confirms one such alternate entry point — a copied Feed post link, opened by a logged-out visitor, offers Sign Up/Login inline. This is USER_PROVIDED for that specific path; other entry points (invite link, direct `/signup` URL) remain unconfirmed.

## Main Screens
1. Landing screen at `/social-login` with social-provider buttons + "Continue with Email" button — [USER_PROVIDED, per this record and the Social Login module record]
2. Login / Sign up tabbed screen (shown after clicking "Continue with Email") — [USER_PROVIDED]
3. Sign up tab: Email, Create Password, Confirm Password fields + Terms & Conditions checkbox + submit button — [USER_PROVIDED]
4. Post-signup state: awaiting email verification — [USER_PROVIDED]
5. Post-verification login screen (presumably the Login tab of the same screen) — [INFERRED]
6. "Create Community" section, landed on after first successful login post-signup — [USER_PROVIDED]
Exact screen names/titles as shown in the UI are UNKNOWN — [NEEDS CONFIRMATION].

## Features
[USER_PROVIDED] Email-based account registration, mandatory Terms & Conditions acceptance, email verification gating, duplicate-email prevention, and a post-login redirect into community creation.

## Functionalities

### 1. Email Sign-Up, Verification & First Login

**1. Functionality name**
Email Sign-Up, Verification & First Login — [USER_PROVIDED] (name derived directly from the described behavior; not a name given verbatim by the user)

**2. Purpose**
[INFERRED] Allow a new user to create a native account with an email/password credential, confirm the email is real and owned by the user before granting access, and then move the verified user into community creation on first login.

**3. Actor/User**
- New user (creating an account for the first time) — [USER_PROVIDED]
- The system itself, as a gatekeeper checking for duplicate/existing emails — [INFERRED]

**4. Preconditions**
- User has navigated to https://app.qa.networked.co/social-login and clicked "Continue with Email" — [USER_PROVIDED]
- User has selected the **Sign up** tab (as opposed to Login) — [USER_PROVIDED]
- The email address used does not already have an account in the system — [USER_PROVIDED] (stated as a rule: duplicate/existing email must not be allowed to create an account again)
- User has access to the inbox of the email address entered, in order to receive and act on the verification email — [INFERRED]

**5. Trigger**
User fills in Email, Create Password, and Confirm Password on the Sign up tab, checks the Terms and Conditions checkbox, and clicks the submit button — [USER_PROVIDED].
⚠️ The user's description names this submit button **"Login"** ("Click on Login button for Sign up"). This is recorded verbatim — see [NEEDS CONFIRMATION](#needs-confirmation) below on whether that is the actual on-screen label (possible mislabeled/reused button) or shorthand in the description.

**6. Main flow**
[USER_PROVIDED]
1. User opens https://app.qa.networked.co/social-login.
2. User clicks "Continue with Email."
3. Two tabs appear: Login and Sign up.
4. User selects the Sign up tab.
5. User enters Email, Create Password, and Confirm Password.
6. User checks the Terms and Conditions checkbox.
7. User clicks the submit ("Login") button to register.
8. System sends a verification email to the address provided.
9. User must verify the email before they are able to log in.
10. Once verified, the user is allowed to log in using the new email and password.
11. On successful first login after verification, the user lands on the **Create Community** section.

**7. Alternative flows**
[USER_PROVIDED, partial] One alternative flow is explicitly stated:
- User attempts to sign up with an email that already has an account → account creation must not be allowed.
Other alternative flows are UNKNOWN — not described. Open questions — [NEEDS CONFIRMATION]:
- User attempts to log in before verifying their email (is it blocked, and with what message?).
- Create Password and Confirm Password do not match.
- Terms and Conditions checkbox is left unchecked and the user tries to submit.
- Invalid/malformed email format.
- Verification link/token expires, or is clicked more than once.
- User needs to resend the verification email — is there a "resend" option?
- User closes the tab/app after signing up but before verifying — can they resume verification later?
- What happens on the Login tab for the duplicate-email case — can the "existing" account log in normally from here?

**8. Success behavior**
[USER_PROVIDED]
- Account is created (pending verification).
- Verification email is received.
- After verifying, login with the new credentials succeeds.
- First successful login lands the user on the Create Community section.
What the user sees at each intermediate step (a "check your email" confirmation screen, success banners, etc.) is UNKNOWN — [NEEDS CONFIRMATION].

**9. Failure behavior**
[USER_PROVIDED, partial] Signing up with a duplicate/existing email must be prevented — the specific error message/UI shown in that case is UNKNOWN — [NEEDS CONFIRMATION].
All other failure cases (bad password format, mismatched confirm password, unchecked T&C, login attempted pre-verification, expired verification link) are UNKNOWN — not described — [NEEDS CONFIRMATION].

**10. UI behavior**
[USER_PROVIDED, partial]
- "Continue with Email" button on the `/social-login` landing page.
- Two-tab toggle: Login / Sign up.
- Sign up tab shows exactly 3 input fields (Email, Create Password, Confirm Password), a Terms and Conditions checkbox, and a submit button (labeled "Login" per the user's description — see flag above).
Field-level UI details (password masking/show-hide toggle, inline validation messages, disabled-until-valid submit button, checkbox styling) are UNKNOWN — [NEEDS CONFIRMATION].

**11. Fields involved**
- Email — [USER_PROVIDED]
- Create Password — [USER_PROVIDED]
- Confirm Password — [USER_PROVIDED]
- Terms and Conditions checkbox (control, not a data-entry field) — [USER_PROVIDED]
No other fields (e.g. name, username, community name at signup time) were mentioned — absence should not be read as confirmation none exist — [NEEDS CONFIRMATION].

**12. Validations**
- Duplicate/existing email must be rejected at sign-up time — [USER_PROVIDED]
- Terms and Conditions checkbox must be checked to sign up (implied as mandatory by "User must select... and Click... for Sign up") — [USER_PROVIDED, implied]
- Email verification must be completed before login is permitted — [USER_PROVIDED]
- Email format validation — [INFERRED, standard practice, not explicitly stated]
- Create Password vs. Confirm Password must match — [INFERRED, standard practice, not explicitly stated]
- Password complexity/strength rules — UNKNOWN — [NEEDS CONFIRMATION]

**13. Business rules**
[USER_PROVIDED]
- A new account cannot be created with an email that already has an account (no duplicate accounts per email).
- Terms and Conditions acceptance is required to sign up.
- Login is not permitted until the email address has been verified.
- The first successful login after sign-up routes the user to the Create Community section (i.e., community creation is part of the mandatory onboarding path, not optional at this stage) — [INFERRED from "must land," treated as a business rule]
Whether a user can have exactly one account per email across *both* Sign Up and Social Login (i.e., is email uniqueness enforced module-wide) is UNKNOWN — [NEEDS CONFIRMATION]; see [[Cross-Module Impact]].

**14. Permissions**
UNKNOWN. Whether the new user automatically becomes Owner/Admin of the community they subsequently create, and what role that grants, is not stated — [NEEDS CONFIRMATION].

**15. API involvement**
UNKNOWN. No endpoint names, request/response shapes, verification-token mechanism, or session/auth token handling were given — [NEEDS CONFIRMATION].

**16. Data involved**
UNKNOWN in detail. At minimum, an email + password credential is persisted, and some verification state (e.g. verified/unverified flag or token with expiry) must exist — [INFERRED, necessary for the described behavior] — exact data model is not confirmed — [NEEDS CONFIRMATION].

**17. Notifications**
- A verification email is sent after sign-up and must be acted on before login — [USER_PROVIDED]
Sender address, subject/content, expiry window, and whether a "resend verification" notification exists are UNKNOWN — [NEEDS CONFIRMATION].

**18. Dependencies**
[INFERRED, not confirmed]
- **Social Login module** — shares the same landing page/URL (`/social-login`) and the same "Login vs Sign up" tab surface; "Continue with Email" is the alternate path into this module from that shared screen.
- **Login module** — the Login tab lives on the same screen, and post-verification login uses the login mechanism. **Now documented: `login-module.md`** (added 2026-08-24, covers "Email/Password Login").
- **Email/notification delivery system** — required to send the verification email.
- **Community module** — the destination ("Create Community" section) after first login.
These are logical dependencies based on the described behavior, not explicitly confirmed — [NEEDS CONFIRMATION].

**19. QA considerations**
[INFERRED]
- Need a reliable way to test email verification end-to-end (test inbox access, ability to click/consume verification links).
- Verify duplicate-email rejection works for: an email that already signed up via this same flow, and — per the cross-module dependency — an email that already exists via Social Login (needs confirmation whether these share one email-uniqueness pool).
- Verify login is actually blocked before verification (currently only "must verify before login" is stated; the exact blocking behavior/message is unconfirmed).
- Verify Confirm Password mismatch, unchecked Terms and Conditions, and invalid email format are all handled (behavior currently unknown for all three).
- Confirm exactly what happens if a user tries to reuse/resubmit an already-consumed or expired verification link.
- Confirm the redirect to "Create Community" happens only on the *first* post-signup login, and what a returning, already-onboarded user sees instead.
- **Flag for product/dev confirmation:** the submit button on the Sign up tab is described as labeled "Login" — confirm whether this is the actual UI label (possible copy/paste defect from the Login tab) or a description shorthand.

**20. Automation considerations**
[INFERRED]
- Email verification will need either a test-mail API (e.g. Mailtrap/Gmail API) or a backend/DB hook to fetch the verification link/token, since clicking a real inbox link is not reliably automatable through the UI alone.
- Duplicate-email tests need seeded/known existing accounts (and, if the Social Login module shares the email pool, an account created via that path as well) to test the cross-path duplicate case.
- Locators for the Sign up tab's submit button should not assume a "Sign Up"-labeled button, given the "Login" label described — confirm the real label before writing selectors, to avoid ambiguity with the Login tab's own submit button.
- Automating "land on Create Community" as a success assertion requires a stable selector/URL for that section, not yet known.
- Password/Confirm Password mismatch and unchecked-checkbox negative tests can't be scripted yet since expected error UI/messages are unconfirmed.

---

## Business Rules
See [Functionality #1 → Business rules](#1-email-sign-up-verification--first-login). No module-level business rules beyond this functionality have been provided.

## Validations
See [Functionality #1 → Validations](#1-email-sign-up-verification--first-login).

## Permissions
See [Functionality #1 → Permissions](#1-email-sign-up-verification--first-login) — currently UNKNOWN.

## Workflows
See [Functionality #1 → Main flow / Alternative flows](#1-email-sign-up-verification--first-login).

## APIs
See [Functionality #1 → API involvement](#1-email-sign-up-verification--first-login) — currently UNKNOWN.

## Database/Data
See [Functionality #1 → Data involved](#1-email-sign-up-verification--first-login) — currently UNKNOWN.

## Notifications
See [Functionality #1 → Notifications](#1-email-sign-up-verification--first-login).

## Integrations
UNKNOWN which email delivery provider is used (e.g. SES, SendGrid, Postmark) — not assuming until confirmed — [NEEDS CONFIRMATION].

## Dependencies
See [Functionality #1 → Dependencies](#1-email-sign-up-verification--first-login).

## Cross-Module Impact
[USER_PROVIDED + INFERRED] This functionality touches modules beyond Sign Up itself:
- **Social Login module** — confirmed shared entry screen/URL (`/social-login`); "Continue with Email" is an alternative path alongside the social-provider buttons documented in `social-login-module.md`. This partially answers that record's open question about the relationship between "Social Login" and "Signup" — they are reached from the same landing page, though whether they share one backend account/email-uniqueness pool is still unconfirmed.
- **Login module** — the Login tab is on the same screen as Sign up, and the post-verification login step uses this mechanism. **This module now has its own knowledge record: `login-module.md`** (added 2026-08-24), which in turn cross-links back to this record.
- **Community module** — first successful login after sign-up lands the user in the "Create Community" section, meaning community creation is part of this flow's success path.
- **Email/Notification system** — sign-up depends on it to deliver the verification email.
None of Community or Email/Notification have their own knowledge records in this project yet — [NEEDS CONFIRMATION]. Recommend documenting those next, since this functionality assumes behavior from both.

## QA Considerations
See [Functionality #1 → QA considerations](#1-email-sign-up-verification--first-login).

## Automation Considerations
See [Functionality #1 → Automation considerations](#1-email-sign-up-verification--first-login).

## Known Issues
UNKNOWN.

## Unknown Information
- Exact on-screen label of the Sign up tab's submit button (described as "Login").
- Failure/error UI and messages for: duplicate email, password mismatch, unchecked T&C, invalid email, pre-verification login attempt.
- Verification email content, sender, link expiry, and resend capability.
- Whether email uniqueness is enforced only within Sign Up or shared with Social Login.
- API/backend details and data model for accounts and verification state.
- Role/permission granted to the new user relative to the community they create.
- Screen names/titles and any confirmation screens (e.g. "check your email").

## Needs Confirmation
- Is "Login" the true on-screen label of the Sign up tab's submit button, or shorthand in the description?
- Does duplicate-email prevention apply across both Sign Up and Social Login, or only within Sign Up?
- What exactly happens if a user tries to log in before verifying their email?
- Are Confirm Password mismatch, unchecked Terms and Conditions, and invalid email format validated, and what do the error states look like?
- Is there a way to resend the verification email, and does the verification link expire?
- What role/permission does the new user get, especially in relation to the community they land on creating?
- Confirmation that this functionality's impact on Social Login, Login, Community, and Email/Notification modules is accurate.

---

## Changelog
- 2026-08-24 — Cross-referenced `feed-module.md`'s "Post Actions Menu" functionality, which confirms a copied Feed post link is a valid alternate entry point offering inline Sign Up/Login to a logged-out visitor. Partially answers (does not fully close) the existing "other entry points" open question. No content deleted or otherwise changed.
- 2026-08-24 — Cross-linked the new **Login module** (`login-module.md`), created after the user described the Login tab's Email/Password flow on this same `/social-login` landing page. Updated Dependencies and Cross-Module Impact to point to that record instead of listing "Login/Authentication" as undocumented.
- 2026-08-24 — Record created. Added Functionality #1: "Email Sign-Up, Verification & First Login," analyzed across the 20-point framework with VERIFIED/USER_PROVIDED/INFERRED/UNKNOWN/NEEDS CONFIRMATION classification. Identified shared entry point with the Social Login module and likely cross-module impact on Login/Authentication, Community, and Email/Notification modules (none yet documented). Flagged the Sign up tab's submit button being described as labeled "Login" for confirmation. No test cases generated.
