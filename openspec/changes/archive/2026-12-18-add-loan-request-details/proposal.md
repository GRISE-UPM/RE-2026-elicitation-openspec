# Proposal

## Why

Loan requests currently do not explicitly require the curator to identify the requested artwork or provide the borrower's information. Recording these details at submission makes each request complete and traceable to the correct artwork and borrowing contact.

## What Changes

- Require each loan request to identify the requested artwork by barcode number.
- Require each loan request to include the borrower's information.
- Reuse the confirmed borrower contact fields of name and email address; treat a work ID as optional only when the borrower has one.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `loan-requests`: Add the required artwork barcode and borrower information to submitted loan requests.

## Impact

Changes loan-request submission, validation, persistence, and review data in the existing loan-requests behavior. It may reuse borrowing institution account and contact data from `loan-user-accounts`, while no user roles or institution eligibility rules are changed.
