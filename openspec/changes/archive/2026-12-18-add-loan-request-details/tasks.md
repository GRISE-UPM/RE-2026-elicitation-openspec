# Tasks

## 1. Request Data Model

- [ ] 1.1 Add barcode and borrower contact fields to loan request submission and persistence; verify a request with a barcode, borrower name, and borrower email is stored and returned with those values.
- [ ] 1.2 Add optional borrower work ID support to loan request data and persistence; verify a request without a work ID remains valid and a request with a work ID stores it.

## 2. Submission Validation

- [ ] 2.1 Require the requested artwork barcode during submission; verify requests missing or using an invalid barcode are rejected according to the existing artwork catalog rules.
- [ ] 2.2 Require borrower name and email address during submission; verify requests missing either contact field are rejected and the optional work ID does not become mandatory.

## 3. Integration Verification

- [ ] 3.1 Update loan-request submission tests and review data; verify the complete submission and rejection scenarios pass alongside existing eligibility, timing, routing, and agreement-number behavior.
