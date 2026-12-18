# Tasks

Prerequisite: the loan-requests domain core (loan request with its works and the approve/refuse decision) from the archived change `add-loan-requests` is implemented. If it is not, implement it first.

## 1. Declared values

- [ ] 1.1 Add the declared value per work of a loan (whole euros, or none yet) and the ten-thousand-euro threshold as a named constant next to the six-month and three-month limits; verify with a unit test that a work of a new approved loan has no declared value
- [ ] 1.2 Implement "declare a value" for a work of an approved loan, where declaring again replaces the earlier value; verify the acceptance tests "Value is declared for a work of an approved loan" and "Value is declared for a work of a pending loan request" pass, plus unit tests that a refused loan request and a work not on the loan are rejected

## 2. Insurance certificates

- [ ] 2.1 Add the certificate record (loan, beneficiary, date received, insured amount per covered work); verify with a unit test that a certificate can cover several works of the same loan
- [ ] 2.2 Implement the "museum is beneficiary" check, with the museum's name as one configured value; verify the acceptance tests "Certificate names the museum as beneficiary" and "Certificate names the borrower as beneficiary" pass
- [ ] 2.3 Implement the "insured for declared value" check (insured amount ≥ declared value; a covered work with no declared value is rejected); verify the acceptance tests "Insured amount equals the declared value" and "Insured amount is below the declared value" pass
- [ ] 2.4 Wire the checks, plus the approved-loan and works-on-the-loan checks, into the "send a certificate" operation, so that a failing certificate is not recorded and the borrower receives every broken rule; verify with a test that a certificate breaking two rules reports both messages, and that one under-insured work rejects the whole certificate

## 3. Can a work travel

- [ ] 3.1 Implement the computed "can travel" status with its reason, following the order in design.md; verify the acceptance tests "Work declared below ten thousand euros", "Work declared at exactly ten thousand euros without a certificate", "Work declared above ten thousand euros with an accepted certificate" and "Work without a declared value" pass
- [ ] 3.2 Verify with a unit test that raising a work's declared value above its accepted certificate's insured amount makes the work show as unable to travel, with the reason "insurance certificate missing"

## 4. Integration

- [ ] 4.1 Run the full test suite and verify that every scenario in `specs/loan-insurance/spec.md`, `openspec/specs/loan-requests/spec.md` and `openspec/specs/loan-extensions/spec.md` has a passing acceptance test
- [ ] 4.2 Run `openspec validate add-loan-insurance --strict` and verify it passes

## Workflow follow-up

- Confirm the proposal's open questions with Elena, especially who declares the value, whether the threshold applies per work, and cover for extended loans. Update the change before archiving if the answers differ from the assumptions.
- Archive the change after review.
