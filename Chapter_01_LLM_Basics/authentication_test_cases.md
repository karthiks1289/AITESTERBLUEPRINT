# Authentication System — Test Cases

- **Source of truth:** Requirement text provided by user (2026-08-04). No PRD, API documentation, logs, screenshots, or test data were provided.
- **Compliance:** Created per `.SKILLS/ch_01_anti_hallucination.md`. No behavior is asserted beyond the provided requirement. Inferences are explicitly labeled.
- **Scope:** Framework-agnostic. Not executable until a test framework, entry points, and test data are supplied.

---

## Verified Facts (extracted from requirement)

| ID | Fact | Source |
|----|------|--------|
| F1 | An Authentication System exists. | Requirement title |
| F2 | Primary authentication is email-and-password-based login. | "Primary Authentication: Email and password-based login" |
| F3 | Login includes "secure validation". | "with secure validation" |
| F4 | Session handling is secure. | "Secure session handling" |
| F5 | Session timeout periods are configurable. | "with configurable timeout periods" |
| F6 | 2FA support exists and is optional. | "Optional 2FA support" |
| F7 | 2FA is for enhanced security. | "for enhanced security" |
| F8 | SSO integration capability exists. | "Enterprise SSO integration capabilities" |
| F9 | SSO targets organizational accounts. | "for organizational accounts" |

---

## Missing / Unknown Information

| ID | Gap | Impact |
|----|-----|--------|
| U1 | Test framework / language / tooling | Test cases cannot be automated |
| U2 | Entry points (API endpoints, UI flow) | Test steps use generic "login entry point" |
| U3 | Definition of "secure validation" (input format rules, credential verification, encryption, hashing) | Some validation behaviors cannot be asserted |
| U4 | Session timeout mechanism (idle vs. absolute), default value, configuration interface (config file, admin UI, env var) | Timeout tests cannot specify values or mechanism |
| U5 | 2FA method (TOTP, SMS, email code, authenticator app) and code lifecycle | 2FA tests use generic "2FA step" |
| U6 | SSO protocol (SAML, OIDC, OAuth 2.0), identity provider, federation flow | SSO tests cannot verify protocol details |
| U7 | Error messages, error codes, status codes | No specific error text/status is asserted |
| U8 | Failed-login behavior (retry limit, lockout, audit) | Not specified; not tested |
| U9 | Test data (valid/invalid credentials, 2FA codes, organizational accounts) | Preconditions requiring data are marked "to be supplied" |

---

## Generated Output — Test Cases

### Login Process

**TC-01 — Login with valid email and password succeeds**
- **Preconditions:** Registered account with valid credentials (test data required — U9).
- **Steps:**
  1. Submit the email and password at the login entry point (U2).
  2. Observe the authentication result.
- **Expected result:** Authentication succeeds and access is granted.
- **Traceability:** F2. **Inference (medium confidence):** valid credentials are accepted by the login.
- **Do NOT assert:** specific error messages, session cookie names, or post-login UI (unspecified).

**TC-02 — Login with an incorrect password does not succeed**
- **Preconditions:** Registered email; a password that is not the account's password.
- **Steps:**
  1. Submit the email and the incorrect password at the login entry point.
  2. Observe the authentication result.
- **Expected result:** Authentication does not succeed; access is not granted.
- **Traceability:** F2, F3. **Inference (medium confidence):** "secure validation" includes verifying the submitted password against the account.
- **Do NOT assert:** the specific failure message, code, or retry behavior (U7, U8).

**TC-03 — Login with an unregistered email does not succeed**
- **Preconditions:** An email that has no account.
- **Steps:**
  1. Submit the unregistered email and any password at the login entry point.
  2. Observe the authentication result.
- **Expected result:** Authentication does not succeed; access is not granted.
- **Traceability:** F2, F3. **Inference (medium confidence):** "secure validation" includes verifying the account exists.
- **Note:** If "secure validation" (U3) is later defined to cover input format rules, additional format-level cases are required.

### Session Management

**TC-04 — Successful login establishes a session**
- **Preconditions:** Valid credentials.
- **Steps:**
  1. Log in (as in TC-01).
  2. Observe the session state after login.
- **Expected result:** A session exists and is associated with the authenticated user.
- **Traceability:** F4. **Inference (medium confidence):** a session is created upon successful login.

**TC-05 — Session ends after the configured timeout period**
- **Preconditions:** An active logged-in session; a configured timeout value T (value and enforcement model unknown — U4).
- **Steps:**
  1. Let time exceed T (behavior during inactivity is undefined — U4).
  2. Attempt to continue using the session.
- **Expected result:** The session is no longer valid; the user must authenticate again.
- **Traceability:** F5. **Inference (low confidence):** timeout applies to inactivity and invalidates the session. Enforcement model (idle vs. absolute) is unspecified.

**TC-06 — Timeout period is configurable**
- **Preconditions:** Access to the configuration interface (mechanism unknown — U4).
- **Steps:**
  1. Configure the timeout to value T1; verify the session lifetime reflects T1 (see TC-05).
  2. Configure the timeout to a different value T2; verify the change takes effect.
- **Expected result:** The effective timeout equals the configured value, and changes when the configured value changes.
- **Traceability:** F5.
- **Do NOT assert:** a default timeout value (not provided).

### Multi-Factor Authentication (2FA)

**TC-07 — 2FA can be enabled on an account**
- **Preconditions:** An authenticated user; 2FA method (unknown — U5).
- **Steps:**
  1. Enable 2FA for the account.
  2. Log out.
- **Expected result:** 2FA is enabled for the account.
- **Traceability:** F6. **Inference (medium confidence):** 2FA is an opt-in per-account setting ("optional").

**TC-08 — Login requires the 2FA step when 2FA is enabled**
- **Preconditions:** Account with 2FA enabled; valid email and password; valid 2FA code of the implemented method (U5).
- **Steps:**
  1. Submit email and password.
  2. Complete the 2FA step with the valid code.
- **Expected result:** Access is granted only after the 2FA step is completed.
- **Traceability:** F6. **Inference (medium confidence):** the 2FA step occurs during login.

**TC-09 — Login does not require a 2FA step when 2FA is not enabled**
- **Preconditions:** Account without 2FA enabled; valid email and password.
- **Steps:**
  1. Submit email and password.
  2. Observe whether a 2FA step is presented.
- **Expected result:** No 2FA step is presented; login completes with email and password only.
- **Traceability:** F6 ("optional" implies absence of the step).

**TC-10 — An incorrect 2FA code does not grant access**
- **Preconditions:** Account with 2FA enabled; valid email and password; an incorrect 2FA code.
- **Steps:**
  1. Submit email and password.
  2. Submit the incorrect 2FA code.
- **Expected result:** Access is not granted.
- **Traceability:** F6, F7. **Inference (medium confidence):** "enhanced security" implies the 2FA code is verified.
- **Do NOT assert:** retry limits, code expiry, or lockout (U5, U8).

### Single Sign-On (SSO)

**TC-11 — An organizational account can log in via SSO**
- **Preconditions:** An organizational account; SSO configuration and identity provider (unknown — U6).
- **Steps:**
  1. Initiate SSO login for the organizational account.
  2. Observe the authentication result.
- **Expected result:** Authentication succeeds via SSO.
- **Traceability:** F8, F9.
- **Do NOT assert:** protocol, IdP name, redirect flows, or coexistence with email/password login (U6; coexistence not stated).

**TC-12 — SSO capability is scoped to organizational accounts**
- **Preconditions:** SSO configuration (U6); a non-organizational account (definition of "organizational" not provided).
- **Steps:**
  1. Attempt SSO login for the non-organizational account.
  2. Observe the result.
- **Expected result:** To be determined from observed behavior; the requirement states SSO is "for organizational accounts" (F9) but does not define behavior for other account types.
- **Traceability:** F9. **Inference (low confidence):** SSO is not applicable to non-organizational accounts.

---

## Not Testable Without Additional Input (Blocked)

1. Session timeout enforcement model, default value, and configuration interface — U4.
2. 2FA method, code validity/expiry rules — U5.
3. SSO protocol and identity provider — U6.
4. Error messages, error codes, status codes — U7.
5. Failed-login policies (lockout, retry limits) — U8 (not in requirement).
6. Password format rules, hashing, and transport security — U3 (not in requirement).
7. Automation — no framework or entry points — U1, U2.

---

## Self-Validation Check

- [x] No error codes, status codes, UI elements, field names, or default values invented.
- [x] Every expected result is traceable to F1–F9.
- [x] Every inference is explicitly labeled with confidence level.
- [x] Items requiring unspecified information are flagged as Missing/Unknown (U1–U9) or Blocked.
- [x] Output is deterministic: same input → same test set.
- [x] No contradiction between test cases and the requirement text.
