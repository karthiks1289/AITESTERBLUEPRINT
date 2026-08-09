# Test Plan — VWO (Wingify) Login Page

| Field | Value |
| --- | --- |
| Application | VWO / Wingify |
| Module | Authentication (Login) |
| URL | https://app.vwo.com/#/login |
| Sprint | Sprint-001 |
| Prepared By | QA Name (TBD) |
| Date | 2026-08-09 |
| Version | 1.0 (Draft) |
| References | [A], [B] (see Appendix B) |

## 1. Objective

Validate the login page of the VWO application — authentication flows, session behavior, and error handling — for correctness and security, with zero reliance on unverified assumptions.

## 2. Scope

### In Scope

- Email + Password login (incl. Remember me)
- Sign in with Google, SSO, and Passkey
- Forgot Password flow
- Session expiry and workspace-redirect behavior
- Sign-up entry point (Start a free trial link)

### Out of Scope

- Post-login features (dashboards, campaigns, VWO editor, reporting)
- Sign-up form validation and billing
- Backend/API-level tests

## 3. Test Strategy

Functional (positive/negative), session & security, integration (Google/SSO/passkey), and exploratory smoke. Manual execution first; automation approach TBC with project team.

## 4. Regression Strategy

- Re-run all login flows (email/password, Google, SSO, passkey) to detect regressions from authentication changes.
- Re-verify session behavior — Remember me (14-day) and 2-hour inactivity expiry.
- Re-verify workspace-redirect logic (last-accessed workspace and primary-workspace fallback).
- Impacted areas: authentication, session management, workspace navigation.

## 5. Automation Strategy

- Framework direction: Selenium + Java + Maven + TestNG, Page Object Model with PageFactory, XPath-only locators (aligned with the project's RICE POT example).
- Automation scope (TBC with project team): LS-02, LS-03, LS-05, LS-14, LS-15, LS-16.
- TBC: CI tool, test repository, automation schedule.

## 6. Test Environment (TBC with Project)

- Browsers: Chrome (referenced in official docs); others TBC
- Devices: desktop, mobile, tablet (docs confirm passkey support on all)
- Test accounts: see Section 7

## 7. Test Data (TBC — User Must Provide)

- Workspace with password set
- New trial workspace without password
- Google Workspace email account
- SSO-configured organization account
- Passkey-enabled device (desktop + mobile)
- Invalid/malformed email & password data

## 8. Test Scenarios

| ID | Scenario | Steps | Expected Result | Source |
| --- | --- | --- | --- | --- |
| LS-01 | Login page loads | Open https://app.vwo.com/#/login in a browser | Sign-in panel renders without page/console errors | [A] |
| LS-02 | Valid email + password login | Enter valid credentials, click Sign In | Redirected to last-accessed workspace dashboard | [A] [B] |
| LS-03 | Remember me ON | Check Remember me, sign in | Session persists up to 14 days on the same browser/device | [A] |
| LS-04 | Remember me OFF | Sign in without checking Remember me | Session expires after 2h inactivity; user auto logged out | [A] |
| LS-05 | Forgot Password flow | Click Forgot Password, enter email, open reset link, set new password | Password reset; login with the new password succeeds | [A] |
| LS-06 | New workspace without password | Attempt email + password login | Login blocked; Forgot Password required to set a password | [A] |
| LS-07 | Sign in with Google | Click Sign in with Google, select a Google Workspace account | Authenticated and logged in | [A] |
| LS-08 | SSO sign-in (org configured) | Click SSO option, authenticate at identity provider | Redirected through IdP and authenticated | [A] |
| LS-09 | Passkey sign-in | Click Sign in with Passkey, verify on device | Logged in without a password | [B] |
| LS-10 | Start a free trial link | Click link at bottom of the sign-in panel | Navigates to sign-up/trial creation | [A] |
| LS-11 | Last workspace remembered | Log out of Workspace 3, sign in again | Redirected to Workspace 3 (not primary workspace) | [A] |
| LS-12 | Workspace fallback | Last workspace revoked/deleted/disabled | Redirected to primary workspace | [A] |
| LS-13 | Unverified email sign-in | Sign in before verifying email | Access limited; verification prompted | [A] |
| LS-14 | Invalid credentials | Enter wrong password | Error displayed (exact message TBC) | Inference |
| LS-15 | Empty fields | Submit with blank email/password | Field-level validation (TBC) | Inference |
| LS-16 | Password masking | Type in the password field | Characters masked | Inference |

**Note:** LS-14 to LS-16 are marked as Inference (low confidence) — exact behavior must be confirmed during test design with real accounts.

## 9. Deliverables

Test plan, detailed test cases, bug reports, test execution summary.

## 10. Entry / Exit Criteria (TBC with Project)

- **Entry:** requirements frozen, test accounts ready, environment stable.
- **Exit:** all LS-01 to LS-13 pass; no open critical/high defects. LS-14 to LS-16 (inference scenarios) are excluded from exit criteria until confirmed with real accounts.

## 11. Roles & Responsibilities

TBD — to be assigned at sprint planning.

## 12. Dependencies & Constraints

### Dependencies

- SSO/IdP configuration available (admin-managed)
- Google Workspace account for Google sign-in testing
- Passkey-capable device/browser
- Valid test accounts (see Section 7)

### Constraints

- SSO sign-in only when the organization has configured SSO
- Passkey sign-in only on supported devices/browsers
- New workspaces are created without a password until set via Forgot Password
- Remember me applies only to the browser/device where selected

## 13. Schedule

TBD — depends on sprint/release plan (Sprint-001).

## 14. Risks & Mitigations

| Risk | Mitigation |
| --- | --- |
| SSO test environment unavailable | Verify with admin; mock via test org |
| No passkey-capable device | Use mobile device / Chrome profile |
| No valid Google Workspace account | Confirm with team |
| Unverified UI error messages | Capture from live run, update plan |

## 15. Defect Management

- Bug tracking tool TBC (to be confirmed with project).
- Flow: raise defect with severity/priority (Critical / High / Medium / Low), link to test scenario ID (LS-xx), retest after fix, run regression on the affected area.
- Defect status lifecycle TBC with the tool used.

## 16. Approvals

TBD

---

## Appendix A — Requirement Traceability

| Requirement (verified fact) | Test Scenario(s) | Test Type | Coverage |
| --- | --- | --- | --- |
| Login page loads / renders | LS-01 | UI / Functional | Smoke |
| Email + Password login | LS-02, LS-14, LS-15, LS-16 | Functional (positive, negative, validation) | Full (LS-02); LS-14 to LS-16 pending confirmation |
| Remember me extends session to 14 days | LS-03 | Functional / Session | Full |
| Session expires after 2h inactivity | LS-04 | Functional / Session | Full |
| Forgot Password flow | LS-05, LS-06 | Functional | Full |
| Sign in with Google | LS-07 | Integration | Full |
| SSO sign-in | LS-08 | Integration | Full |
| Passkey sign-in | LS-09 | Integration | Full |
| Start a free trial link | LS-10 | Functional / UI | Full |
| Last workspace remembered on login | LS-11 | Functional / Session | Full |
| Workspace fallback (revoked/deleted) | LS-12 | Functional / Session | Full |
| Email verification requirement | LS-13 | Functional | Full |

## Appendix B — References (Verified Facts)

| Ref | Verified fact | Source |
| --- | --- | --- |
| [A] | Email + Password sign-in with Remember me and Sign In button; Google, SSO, and passkey login options; Forgot Password flow; free trial link; 2h session expiry / 14-day Remember me; last-accessed workspace redirect and primary-workspace fallback; new workspaces created without password; email verification required (link expires after 2 hours); public email domains restricted on sign-up | Wingify help — [Create, Sign In, and Manage Access to Your Wingify Workspace](https://help.wingify.com/hc/en-us/articles/58760898355609-Create-Sign-In-and-Manage-Access-to-Your-Wingify-Workspace) |
| [B] | "Sign in with Passkey" login option; WebAuthn; device/browser must support passkeys | Wingify help — [Use Passkeys to Log In to Your Wingify Account](https://help.wingify.com/hc/en-us/articles/58761354676249-Use-Passkeys-to-Log-In-to-Your-Wingify-Account) |

## Appendix C — Missing / Unknown Information

- Exact field labels, placeholders, and panel layout
- Exact validation messages (empty/invalid email, wrong password)
- Password complexity rules; failed-attempt lockout / CAPTCHA / MFA policies
- Full browser/OS support matrix (only Chrome referenced in docs)
- Post-login redirect URL for first-time users; accessibility (WCAG) details
- Bug tracking tool (see Section 15)
- CI tool and test repository for automation (see Section 5)
