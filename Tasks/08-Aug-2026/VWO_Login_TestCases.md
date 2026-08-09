# VWO (Wingify) Login Page — Test Cases

- **Source of truth:** Official Wingify help documentation — [Create, Sign In, and Manage Access to Your Wingify Workspace](https://help.wingify.com/hc/en-us/articles/58760898355609-Create-Sign-In-and-Manage-Access-to-Your-Wingify-Workspace) [A] and [Use Passkeys to Log In to Your Wingify Account](https://help.wingify.com/hc/en-us/articles/58761354676249-Use-Passkeys-to-Log-In-to-Your-Wingify-Account) [B]. No PRD, API documentation, logs, screenshots, or test data were provided.
- **Compliance:** Created per `.SKILLS/ch_01_anti_hallucination.md` and `Chapter_02_Prompt_Engineering/PROMPT_TESTCASE_TEMPLATE_AI.md`. No behavior is asserted beyond the provided documentation. Inferences are explicitly labeled.
- **Scope:** Framework-agnostic. Not executable until a test framework, entry points, and test data are supplied.
- **Related plan:** `Tasks/08-Aug-2026/VWO_Login_TestPlan.md` (Sprint-001) — scenario IDs LS-01 to LS-16 trace to these test cases.

---

## Verified Facts (extracted from official documentation)

| ID | Fact | Source |
|----|------|--------|
| F1 | The login page is at https://app.vwo.com/#/login | [A] |
| F2 | Email + Password sign-in is available with Email address, Password, optional Remember me, and a Sign In button | [A] |
| F3 | Remember me extends the session to up to 14 days on the same browser/device | [A] |
| F4 | Without Remember me, the session expires after 2 hours of inactivity | [A] |
| F5 | Forgot Password flow exists: click Forgot Password, enter email, receive reset link, set new password | [A] |
| F6 | New workspaces are created without a password; Forgot Password is required to set one | [A] |
| F7 | Sign in with Google is available for Google Workspace emails | [A] |
| F8 | SSO sign-in is available only when the organization has configured SSO | [A] |
| F9 | Passkey sign-in ("Sign in with Passkey") is available on supported devices/browsers | [B] |
| F10 | A Start a free trial link exists at the bottom of the sign-in panel | [A] |
| F11 | Wingify remembers the last-accessed workspace and redirects there on login | [A] |
| F12 | If the last-accessed workspace is revoked/deleted/disabled, the user is redirected to the primary workspace | [A] |
| F13 | Email verification is required for continued access; the verification link expires after 2 hours | [A] |
| F14 | Sign-up restricts public email domains (e.g., gmail.com) | [A] |

---

## Missing / Unknown Information

| ID | Gap | Impact |
|----|-----|--------|
| U1 | Test framework / language / tooling | Test cases cannot be automated |
| U2 | Entry points (exact field labels, placeholders, panel layout) | Test steps use documented flow, not exact UI labels |
| U3 | Exact validation messages (empty/invalid email, wrong password) | Expected results use behavior, not specific error text |
| U4 | Password complexity rules; failed-attempt lockout / CAPTCHA / MFA policies | Lockout/retry/2FA behaviors cannot be asserted |
| U5 | Full browser/OS support matrix (only Chrome referenced in docs) | Cross-browser tests limited to documented facts |
| U6 | Post-login redirect URL for first-time users; accessibility (WCAG) details | Not verified; not asserted |
| U7 | Test data (valid credentials, Google Workspace account, SSO org account, passkey device) | Preconditions requiring data are marked "to be supplied" |

---

## Generated Output — Test Cases

### Login Page Load

**TC-01 — Login page loads successfully (LS-01)**
- **Preconditions:** Browser with network access to https://app.vwo.com.
- **Steps:**
  1. Navigate to https://app.vwo.com/#/login (F1).
  2. Observe the page renders.
- **Expected result:** The sign-in panel renders without page errors.
- **Traceability:** F1. **Inference (medium confidence):** the panel renders without console errors (not documented).
- **Do NOT assert:** exact layout, field labels, or placeholder text (U2).

### Email + Password Login

**TC-02 — Login with valid email and password succeeds (LS-02)**
- **Preconditions:** Workspace with a password set; valid credentials (test data required — U7).
- **Steps:**
  1. Enter the email and password (F2).
  2. Click Sign In (F2).
- **Expected result:** Authentication succeeds and the user is redirected to the last-accessed workspace (F11).
- **Traceability:** F2, F11. **Inference (medium confidence):** valid credentials are accepted (implied by "sign in" flow).
- **Do NOT assert:** specific post-login dashboard content (not documented).

**TC-03 — Login with an incorrect password does not succeed (LS-14)**
- **Preconditions:** Registered email; a password that is not the account's password.
- **Steps:**
  1. Enter the email and the incorrect password.
  2. Click Sign In.
- **Expected result:** Authentication does not succeed; access is not granted.
- **Traceability:** F2. **Inference (low confidence):** an error is displayed (exact message not documented — U3).
- **Do NOT assert:** the specific error message, retry behavior, or lockout policy (U3, U4).

**TC-04 — Login with an unregistered email does not succeed (LS-14)**
- **Preconditions:** An email that has no account.
- **Steps:**
  1. Enter the unregistered email and any password.
  2. Click Sign In.
- **Expected result:** Authentication does not succeed; access is not granted.
- **Traceability:** F2. **Inference (low confidence):** an error is displayed (exact message not documented — U3).

**TC-05 — Submit with empty fields shows validation (LS-15)**
- **Preconditions:** None.
- **Steps:**
  1. Leave email and password blank.
  2. Click Sign In.
- **Expected result:** Submission is blocked with field-level validation.
- **Traceability:** F2. **Inference (low confidence):** field-level validation exists (not documented — U3).
- **Do NOT assert:** exact validation messages (U3).

**TC-06 — Password field masks input (LS-16)**
- **Preconditions:** None.
- **Steps:**
  1. Type characters in the password field.
- **Expected result:** Characters are masked.
- **Traceability:** F2. **Inference (low confidence):** the password field masks input (standard password field behavior, not documented).

### Remember Me / Session

**TC-07 — Remember me extends session to 14 days (LS-03)**
- **Preconditions:** Valid credentials; same browser/device.
- **Steps:**
  1. Check Remember me (F2).
  2. Sign in.
  3. Close and reopen the browser within 14 days.
- **Expected result:** The session persists up to 14 days on the same browser/device (F3).
- **Traceability:** F3.

**TC-08 — Without Remember me, session expires after 2 hours of inactivity (LS-04)**
- **Preconditions:** Valid credentials; Remember me unchecked.
- **Steps:**
  1. Sign in without checking Remember me (F2).
  2. Leave the session inactive beyond 2 hours (F4).
  3. Attempt to continue using the session.
- **Expected result:** The session expires after 2 hours of inactivity; the user must sign in again (F4).
- **Traceability:** F4.

### Forgot Password

**TC-09 — Forgot Password flow resets the password (LS-05)**
- **Preconditions:** Registered email address.
- **Steps:**
  1. Click Forgot Password (F5).
  2. Enter the registered email (F5).
  3. Open the reset email and click the link (F5).
  4. Enter and confirm the new password (F5).
  5. Sign in with the new password (F5).
- **Expected result:** Password is reset; sign-in with the new password succeeds.
- **Traceability:** F5.

**TC-10 — New workspace without a password requires Forgot Password (LS-06)**
- **Preconditions:** A newly created trial workspace; no password set (F6).
- **Steps:**
  1. Attempt email + password sign-in (F6).
  2. Use Forgot Password to set a password (F6).
  3. Sign in with the new password.
- **Expected result:** Direct email + password login is not possible until a password is set; after setting one via Forgot Password, sign-in succeeds (F6).
- **Traceability:** F6.

### Alternative Sign-In Methods

**TC-11 — Sign in with Google (LS-07)**
- **Preconditions:** Google Workspace email registered to the workspace (F7); Google account access.
- **Steps:**
  1. Click Sign in with Google (F7).
  2. Select the registered Google Workspace account.
- **Expected result:** Authentication succeeds and the user is logged in (F7).
- **Traceability:** F7.

**TC-12 — SSO sign-in for an organization with SSO configured (LS-08)**
- **Preconditions:** Organization with SSO configured; organizational account (F8).
- **Steps:**
  1. Initiate the SSO sign-in option (F8).
  2. Authenticate at the identity provider.
- **Expected result:** The user is authenticated via the identity provider (F8).
- **Traceability:** F8.
- **Do NOT assert:** SSO protocol, IdP name, or redirect details (not documented).

**TC-13 — Passkey sign-in (LS-09)**
- **Preconditions:** Passkey saved for the account; supported device/browser (F9).
- **Steps:**
  1. Click Sign in with Passkey (F9).
  2. Select the saved passkey and verify identity with the device method.
- **Expected result:** The user is logged in without a password (F9).
- **Traceability:** F9.

**TC-19 — Google sign-in with an unregistered Google account does not succeed (LS-07)**
- **Preconditions:** A Google account not registered to any workspace (F7).
- **Steps:**
  1. Click Sign in with Google (F7).
  2. Select the Google account that is not registered to a workspace.
- **Expected result:** Authentication does not succeed; access is not granted.
- **Traceability:** F7. **Inference (low confidence):** unregistered Google accounts are rejected (docs state the option works for Google Workspace emails registered to the workspace).
- **Do NOT assert:** specific error message or redirect behavior (U3, U6).

**TC-20 — SSO sign-in fails when SSO is not configured (LS-08)**
- **Preconditions:** Organization without SSO configured (F8).
- **Steps:**
  1. Attempt the SSO sign-in option (F8).
- **Expected result:** SSO sign-in is not available or does not complete; the user is not authenticated via SSO.
- **Traceability:** F8. **Inference (low confidence):** SSO is unavailable without organization configuration (docs state the option is available only when configured).
- **Do NOT assert:** specific error message or fallback behavior (U3, U6).

**TC-21 — Passkey sign-in with no saved passkey does not succeed (LS-09)**
- **Preconditions:** Account without a saved passkey; supported device/browser (F9).
- **Steps:**
  1. Click Sign in with Passkey (F9).
  2. Observe whether a passkey is presented for selection.
- **Expected result:** Sign-in does not succeed without a saved passkey.
- **Traceability:** F9. **Inference (low confidence):** no passkey is available for selection (docs describe the flow as selecting a saved passkey).
- **Do NOT assert:** specific error message or fallback behavior (U3, U6).

**TC-14 — Start a free trial link (LS-10)**
- **Preconditions:** None.
- **Steps:**
  1. Click Start a free trial at the bottom of the sign-in panel (F10).
- **Expected result:** The sign-up/trial creation flow is opened (F10).
- **Traceability:** F10.

**TC-18 — Sign-up restricts public email domains (LS-10)**
- **Preconditions:** None.
- **Steps:**
  1. From the sign-in panel, open the free trial/sign-up flow (F10).
  2. Enter an email from a public domain (e.g., gmail.com) (F14).
- **Expected result:** An error message is displayed and sign-up does not proceed (F14).
- **Traceability:** F14. **Inference (low confidence):** the restriction applies at sign-up entry point, not login (documented under sign-up, not login).
- **Do NOT assert:** exact error message text (U3).

### Workspace Redirect Behavior

**TC-15 — User is redirected to the last-accessed workspace (LS-11)**
- **Preconditions:** Access to multiple workspaces; signed out from Workspace 3 (F11).
- **Steps:**
  1. Sign in (any method).
- **Expected result:** The user is redirected to Workspace 3, not the primary workspace (F11).
- **Traceability:** F11.

**TC-16 — Fallback to primary workspace when last workspace is unavailable (LS-12)**
- **Preconditions:** Last-accessed workspace revoked/deleted/disabled (F12).
- **Steps:**
  1. Sign in.
- **Expected result:** The user is redirected to the primary workspace (F12).
- **Traceability:** F12.

### Email Verification

**TC-17 — Unverified email limits access (LS-13)**
- **Preconditions:** Account signed up but email not yet verified (F13).
- **Steps:**
  1. Sign in.
  2. Observe access state.
- **Expected result:** Access is limited; verification is prompted (F13).
- **Traceability:** F13.
- **Do NOT assert:** exact blocking behavior or UI (not documented).

---

## Not Testable Without Additional Input (Blocked)

1. Exact validation messages and field labels — U2, U3.
2. Password complexity rules, failed-attempt lockout, CAPTCHA, MFA/2FA — U4.
3. Cross-browser/OS compatibility beyond Chrome — U5.
4. Post-login redirect URL for first-time users; accessibility (WCAG) — U6.
5. Automation — no framework or entry points — U1, U7.

---

## Existing Test Cases That Can Be Reused, Modified, or Extended

- `Chapter_01_LLM_Basics/authentication_test_cases.md` — same source format; its TC-01, TC-02, TC-04, TC-05 (generic login/session) can be **reused as templates** and adapted to the VWO login page (modified).
- `Tasks/08-Aug-2026/VWO_Login_TestPlan.md` — scenarios LS-01 to LS-16 are **extended** into TC-01 to TC-21 here (traceability retained).

---

## Regression-Impact Areas

- Email + password login, Remember me, and session expiry (TC-02, TC-07, TC-08) — changes to authentication/session management.
- Alternative sign-in methods — Google, SSO, passkey (TC-11, TC-12, TC-13, TC-19, TC-20, TC-21).
- Workspace redirect and fallback logic (TC-15, TC-16).
- Forgot Password and email verification (TC-09, TC-10, TC-17).
- Sign-up flow and public-domain restriction (TC-14, TC-18).

---

## Coverage Gaps

- No test data available (U7) — all "valid credentials" preconditions are blocked until supplied.
- Error-message text, lockout, and MFA behavior (U3, U4) not covered — documented, not testable from available information.
- No automation coverage (U1) — manual execution only.
- TC-18, TC-19, TC-20, TC-21 are negative/inference scenarios pending confirmation with real accounts (U7).

---

## Self-Validation Check

- [x] No error codes, status codes, UI element names, or default values invented.
- [x] Every expected result is traceable to F1–F14 or explicitly labeled as Inference with a confidence level.
- [x] No behavior asserted beyond the official Wingify documentation.
- [x] Items requiring unspecified information are flagged as Missing/Unknown (U1–U7) or Blocked.
- [x] Output is deterministic: same input → same test set.
- [x] No contradiction between test cases and the test plan (LS-01 to LS-16) or the documentation.
