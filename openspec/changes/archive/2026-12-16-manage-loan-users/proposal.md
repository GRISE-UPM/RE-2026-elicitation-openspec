# Proposal

## Why

Loan requests and loans need to be recorded against the borrowing institution and the museum staff involved. The system needs account records with the contact and role information identified in the elicitation.

## What Changes

- Add accounts for borrowing institutions, recording the contact person's name and email address and optionally the institution's name and contact details.
- Support staff accounts for registrar staff, curators, the conservator, and the director, recording each staff member's name and title or role.
- Make these accounts available for recording loan requests and loans.

## Capabilities

### New Capabilities
- `loan-user-accounts`: Maintain accounts for borrowing institutions and museum staff involved in loans.

### Modified Capabilities

## Impact

- Adds a new loan-user-accounts specification capability.
- The repository contains no application code, APIs, or established persistence design. Authentication, staff permissions, and account-to-loan relationship details are not defined by this change.
