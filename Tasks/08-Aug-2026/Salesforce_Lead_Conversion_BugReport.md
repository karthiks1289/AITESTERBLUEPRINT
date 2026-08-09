# Bug Report — Lead Conversion Fails for Sales Rep

- **Compliance:** Created per `.SKILLS/ch_01_anti_hallucination.md` and `Chapter_02_Prompt_Engineering/PROMPT_BUG_TEMPLATE_AI.md`. No behavior is asserted beyond the user-provided input. Missing values are marked **[Information Required]** and are not fabricated.
- **Source of input:** User-reported issue (no PRD, test case, screenshots, logs, or test data provided).

---

## Verified Facts (extracted from user input)

| ID | Fact | Source |
|----|------|--------|
| F1 | The user role performing the action is a Sales Rep | User input |
| F2 | The flow is: log into Salesforce as Sales Rep → click Leads tab → enter all required information → click Convert button | User input |
| F3 | Expected behavior: the Lead converts to Account, Contact and Opportunity | User input |
| F4 | Actual behavior: an exception is displayed — "You are unable to convert the lead" | User input |
| F5 | Environment where the issue occurred: QA | User confirmation |
| F6 | Reproducibility: occurs every time (10/10) | User confirmation |
| F7 | Severity: High; Priority: High | User confirmation |
| F8 | Test data: generic lead record | User confirmation |

---

## Missing / Unknown Information

| ID | Gap | Impact |
|----|-----|--------|
| U1 | Test data field values (Lead name, company) | Steps cannot be executed with concrete values; generic lead used |
| U2 | Exact error-message format, where it appears (popup / inline / page), and whether any partial records were created | Actual Result detail is limited to the message text |
| U3 | Browser, OS, Salesforce edition/version | Not captured |
| U4 | Root cause (e.g., permission, required-field mapping, duplicate, validation rule) | Not stated; must not be assumed |

---

## Generated Output — Bug Report

**Title:**
QA : Sales Rep is unable to convert Lead to Account, Contact and Opportunity — error "You are unable to convert the lead"

**Description:**
When a Sales Rep attempts to convert a Lead from the Leads tab after entering all the required information and clicking the Convert button, the system displays the exception "You are unable to convert the lead" instead of converting the Lead into Account, Contact and Opportunity records. The conversion does not complete.

**Preconditions:**
- User is logged in as a Sales Rep (F1).

**Test Data:**
Generic lead record with all required fields filled (F8). Specific field values (name, company) not provided.

**Steps to Reproduce:**
1. Log in to Salesforce as a Sales Rep (F1).
2. Click on the Leads tab (F2).
3. Enter all the required information (F2).
4. Click on the Convert button (F2).

**Expected Result:**
Lead should get converted to Account, Contact and Opportunity (F3).

**Actual Result:**
An exception is displayed: "You are unable to convert the lead" (F4). The Lead is not converted; no Account, Contact or Opportunity is created (Inference, low confidence — whether any partial records are created is not stated, U2).

**Environment:**
QA (F5). Browser/OS/Salesforce edition not captured (U3).

**Reproducibility:**
10/10 — occurs every time (F6)

**Severity:**
High (F7)

**Priority:**
High (F7)

**Business/Functional Impact:**
[If provided/relevant] — The Sales Rep cannot convert Leads into Account, Contact and Opportunity records, blocking the sales pipeline for this user role. (Impact inferred from the described flow, F1–F4.)

**Reference:**
None provided.

**Evidence:**
None provided.

---

## Self-Validation Check

- [x] Title reflects the actual problem; no unsupported environment or version added.
- [x] Description is factual and limited to user-provided input (F1–F4).
- [x] Steps are sequential, executable, and contain no invented buttons, fields, URLs, or values.
- [x] Expected Result matches the user-provided expected behavior (F3).
- [x] Actual Result preserves the exact error message: "You are unable to convert the lead" (F4).
- [x] Inferred content is explicitly labeled "Inference (low confidence)".
- [x] Environment (QA), Reproducibility (10/10), Severity (High), Priority (High), and Test Data (generic lead) come from user confirmation (F5–F8).
- [x] No root cause stated (U4 remains unresolved).
- [x] No contradiction between the report and the user input.
- [x] Output is deterministic: same input → same bug report.
