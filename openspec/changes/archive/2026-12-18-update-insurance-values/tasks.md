# Tasks

Prerequisite: the insurance model of the archived change `add-loan-insurance` (declared value per work of a loan, certificate record and its checks) and the courier rule of `add-loan-transport` are implemented. If they are not, implement them directly with the rules of this change instead of the old ones.

## 1. Roles and the insured value

- [ ] 1.1 Give each operation the role of the person acting (`curator`, `registrar` or `borrower`), reusing the registrar's-office membership the courier rule already uses; verify with a unit test that each role is passed through and the courier check still passes for a registrar
- [ ] 1.2 Rename the declared value of a work on a loan to the insured value, and drop any stored declared values; verify with a unit test that a work of an approved loan has no insured value until one is set
- [ ] 1.3 Replace "declare a value" with "set the insured value", allowed only for a curator and only for a work of an approved loan; verify the acceptance tests "Curator sets the insured value of a work of an approved loan", "Borrower tries to set the value of a work" and "Value is set for a work of a pending loan request" pass, and remove the acceptance tests of the removed requirement "Borrower declares the value of each lent work"

## 2. Certificate checks

- [ ] 2.1 Make the "insured for declared value" check read the insured value and give the new message; verify the acceptance tests "Insured amount equals the insured value" and "Insured amount is below the insured value" pass
- [ ] 2.2 Update the existing acceptance tests "Certificate names the museum as beneficiary", "Certificate names the borrower as beneficiary", "Certificate covers the whole time away", "Certificate covers only the exhibition", "Work declared below ten thousand euros" and "Work declared at exactly ten thousand euros" to set the value as the curator; verify they pass unchanged in outcome
- [ ] 2.3 Add the policy kind (`loan` or `annual`) to the certificate record and the "Policy for this loan" check; verify the acceptance tests "Certificate from a policy for the loan" and "Certificate from an annual policy" pass, plus a unit test that a certificate breaking this rule and the beneficiary rule reports both messages

## 3. Certificate deadline

- [ ] 3.1 Add the planned shipping date of a work on an approved loan, recorded by the registrar's office; verify with a unit test that it can be recorded and that a borrower cannot record it
- [ ] 3.2 Replace the seven-days-after-arrival rule with the computed certificate status (received, overdue, not received) using a thirty-day constant before the planned shipping date; verify the acceptance tests "Certificate received thirty days before shipping", "Certificate not received thirty days before shipping" and "Certificate not yet due" pass, plus unit tests that a work without a planned shipping date is never overdue and that a work under ten thousand euros is never overdue; remove the tests of the removed requirement "Insurance certificate is due one week after the work arrives"

## 4. Courier rule

- [ ] 4.1 Make the courier departure guard read the insured value; verify the acceptance tests of "Works worth more than one hundred thousand euros travel with a courier" pass with values set by the curator, including "Work declared at exactly one hundred thousand euros"

## 5. Integration

- [ ] 5.1 Run the full test suite and verify that every scenario in this change's `specs/loan-insurance/spec.md` and `specs/loan-transport/spec.md`, and in the main specs `loan-requests`, `loan-extensions`, `loan-tracking` and `condition-reports`, has a passing acceptance test
- [ ] 5.2 Run `openspec validate update-insurance-values --strict` and verify it passes

## Workflow follow-up

- Confirm the proposal's open questions with Elena, especially who records the shipping date, whether a work can ship without its certificate, and which curators may set the insured value. Update the change before archiving if the answers differ from the assumptions.
- After archiving, update the Purpose of `openspec/specs/loan-insurance/spec.md`: it still says the borrower declares the value.
- Archive the change after review.
