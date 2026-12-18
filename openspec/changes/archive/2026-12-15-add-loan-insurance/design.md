# Design

## Context

Greenfield: the repository holds no code yet. The `loan-requests` design (archived change `2026-12-15-add-loan-requests`) sets out the domain core. A loan request lists works by inventory number and has a status (`pending`, `approved`, `refused`). Lending rules are separate named checks that run before anything is recorded. `loan-extensions` follows the same pattern. This change adds insurance on top of that core and assumes the core is implemented first. The behaviour to build is in `specs/loan-insurance/spec.md`. The motivation, assumptions and open points are in proposal.md.

## Goals / Non-Goals

**Goals:**
- Declared values and insurance certificates are recorded per work of an approved loan, with the same check-then-record pattern as loan requests and extensions.
- "Can this work travel?" is computed from the recorded facts, not stored, so it never goes stale when a value or certificate changes.
- Each insurance rule is a separate named check. Rules still open with the client (proposal.md - Open Questions 1 to 5) can then be changed locally.
- Acceptance tests mirror the spec scenarios one to one.

**Non-Goals:**
- Recording the actual departure or return of works, and blocking a departure.
- Checking the certificate's period of cover against the loan dates or an approved extension (Open Questions 4 and 5).
- Storing or reading the certificate document itself. Only its facts are recorded.
- Notifications to borrowers, user interface and authentication, as for loan requests.

## Decisions

### Declared value is held per work of a loan
Each work of a loan gets a declared value: an amount in whole euros, or none yet. It belongs to the work *on that loan*, not to the work in the collection, because the same work can be lent again with another value. Declaring again replaces the earlier value.
- *Alternative*: a value on the collection record of the work. Rejected: the client tied the value to what the borrower declares for a loan.
- Replacing a value does not re-check certificates already accepted. The "can travel" computation compares the current declared value with each certificate's insured amount, so a raised value makes a lower certificate no longer cover the work.

### Certificate is a separate record covering one or more works
A certificate holds: the loan, the beneficiary named on it, the date received, and for each work it covers, the insured amount. It is checked at submission. A certificate that breaks a rule is not recorded, and the borrower gets every broken rule at once, as for loan requests. Checks:
- **Approved loan**: the loan request has status `approved`, and every covered work belongs to that loan.
- **Museum is beneficiary**: the beneficiary is the Riverside Regional Museum. The museum's name is one configured value.
- **Insured for declared value**: for each covered work, the work has a declared value and the insured amount is at least that value.
- A rejected work rejects the whole certificate. Accepting it for some works only would leave a certificate on file that does not match what the insurer issued.

### "Can travel" is a computed status with a reason
For a work of an approved loan, in order:
1. No declared value → cannot travel, reason "value not declared".
2. Declared value below the threshold → can travel.
3. An accepted certificate covers the work for at least its current declared value → can travel.
4. Otherwise → cannot travel, reason "insurance certificate missing".

The ten-thousand-euro threshold is a named constant next to the six-month and three-month limits. The comparison is strict (`value < 10,000`). If Elena answers Open Question 3 with a threshold per loan, step 2 changes to sum the loan's values, and nothing else changes.

### Amounts as whole euros
Values and insured amounts are integers in euros. Cents are not needed for insurance values, and integers avoid rounding at the threshold.

## Risks / Trade-offs

- [The value may be declared by the museum, not the borrower (Open Question 1)] → Who may declare is one guard on the declare operation. The model does not change.
- [No deadline for certificates (Open Question 2): an approved loan can sit without insurance indefinitely] → The "can travel" status makes the gap visible. A deadline check can be added later.
- [The certificate's period of cover is not checked, so a certificate may lapse before the extended return date (Open Questions 4 and 5)] → Add a cover period to the certificate record and a fourth check when Elena confirms the rule.
- [Certificates are accepted automatically once the rules pass (Open Question 7)] → If the registrar's office must accept each one, add a `received → accepted` step. "Can travel" then counts only accepted certificates, which it already names.
