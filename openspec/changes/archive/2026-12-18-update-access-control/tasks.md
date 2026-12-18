# Tasks

## 1. Sign-in

- [ ] 1.1 Add a director role and refuse sign-in to people from borrowing institutions (design D2), and verify with tests the scenarios of "Only museum users can sign in"

## 2. Permissions

- [ ] 2.1 Give the director read-only access to loans (design D1), and verify with tests the scenarios of "Non-registrars can read loan information"
- [ ] 2.2 Let curators and the conservator record reviews without being allowed to change loan documents (design D3), and verify with tests the scenarios of "Only the registrar's office changes loan documents"

## 3. Integration

- [ ] 3.1 Sign in as the director, a curator, the conservator and a borrower, and verify that the borrower is refused, the director can only read, and the curator and conservator can record reviews but not change documents

## Workflow follow-up

- After archiving, rewrite the Purpose of `openspec/specs/access-control/spec.md` to include the director, and commit.
- Resolve the "Registrar edits a document" conflict with `update-loan-documents`.
- Archive the change with `/openspec-archive-change` once it is reviewed, and commit the result.
