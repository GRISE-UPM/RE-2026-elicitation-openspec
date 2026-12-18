# Tasks

## 1. Sign-in

- [ ] 1.1 Define the roles registrar staff, head of the registrar's office, curator and conservator (design D1, D2), and verify with a test that each user has exactly one of them
- [ ] 1.2 Let only users with one of these roles sign in and refuse wrong credentials without revealing who is registered, and verify with tests the scenarios of "Only authorised people can sign in"
- [ ] 1.3 Require a signed-in user for every consultation and change, and verify with a test the scenario of "Every action needs a signed-in user"

## 2. Loan documents

- [ ] 2.1 Allow only registrar staff to attach, replace or remove loan documents while others can consult them (design D3, D4), and verify with tests the scenarios of "Only the registrar's office changes loan documents"

## 3. Loan records

- [ ] 3.1 Offer no way to delete a loan record in any state and refuse any attempt (design D5), and verify with tests the scenarios of "Loan records are never deleted"

## 4. Integration

- [ ] 4.1 Sign in as each role and as an unregistered person, try to change a document and delete a loan, and verify that only registrar staff change the document and nobody deletes the loan

## Workflow follow-up

- Implement and archive the earlier changes before this one.
- Confirm decisions D1 to D5 in `design.md` with the head of the registrar's office before implementation.
- Archive the change with `/opsx:archive` once it is reviewed, and commit the result.
