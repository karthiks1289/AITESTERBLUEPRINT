# Test Plan — VWO (Wingify) Login Page

| Field | Value |
| --- | --- |
| Application | VWO / Wingify |
| Module | Authentication (Login) |
| URL | https://app.vwo.com/#/login |
| Prepared By | \<QA Name\> |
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

## 4. Test Environment (TBC with Project)

- Browsers: Chrome (referenced in official docs); others TBC
- Devices: desktop, mobile, tablet (docs confirm passkey support on all)
- Test accounts: see Section 5

## 5. Test Data (TBC — User Must Provide)

- Workspace with password set
- New trial workspace without password
- Google Workspace email account
- SSO-configured organization account
- Passkey-enabled device (desktop + mobile)
- Invalid/malformed email & password data

## 6. Test Scenarios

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

## 7. Deliverables

Test plan, detailed test cases, bug reports, test execution summary.

## 8. Entry / Exit Criteria (TBC with Project)

- **Entry:** requirements frozen, test accounts ready, environment stable.
- **Exit:** all LS-01 to LS-13 pass; no open critical/high defects.

## 9. Roles & Responsibilities

TBD — to be assigned at sprint planning.

## 10. Schedule

TBD — depends on sprint/release plan.

## 11. Risks & Mitigations

| Risk | Mitigation |
| --- | --- |
| SSO test environment unavailable | Verify with admin; mock via test org |
| No passkey-capable device | Use mobile device / Chrome profile |
| No valid Google Workspace account | Confirm with team |
| Unverified UI error messages | Capture from live run, update plan |

## 12. Approvals

TBD

---

## Appendix A — Requirement Traceability

| Requirement (verified fact) | Test Scenario(s) |
| --- | --- |
| Email + Password login | LS-02, LS-14, LS-15, LS-16 |
| Remember me extends session to 14 days | LS-03 |
| Session expires after 2h inactivity | LS-04 |
| Forgot Password flow | LS-05, LS-06 |
| Sign in with Google | LS-07 |
| SSO sign-in | LS-08 |
| Passkey sign-in | LS-09 |
| Start a free trial link | LS-10 |
| Last workspace remembered on login | LS-11 |
| Workspace fallback (revoked/deleted) | LS-12 |
| Email verification requirement | LS-13 |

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
