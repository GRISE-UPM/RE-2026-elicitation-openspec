# Proposal

## Why

During Interview 2, Elena clarified four critical governance and daily-operations rules for loan management: only museums, foundations, and public institutions may borrow works; every loan is approved by the head of the registrar's office; late returns incur a €100 per day fee; and registrar staff need a clear overview list of all loans showing borrower, artwork title, and return date.

## What Changes

- Restrict loan request eligibility exclusively to museums, foundations, and public institutions.
- Refine loan approval authority to require approval by the head of the registrar's office (resolving the Session 1 ambiguity).
- Enforce automatic calculation and tracking of the €100 per calendar day late-return fee.
- Add a loan overview list displaying borrower name, artwork title, and scheduled return date for all loans.

## Capabilities

### New Capabilities

<!-- None -->

### Modified Capabilities

- `loan-requests`: Add borrower institution eligibility, €100/day late-return fee, and loan overview list; modify loan approval authority to specify the head of the registrar's office.

## Impact

- Updates `openspec/specs/loan-requests/spec.md`.
- Late-return fees link with financial tracking in `loan-insurance` / the museum accounting system.
- Directly improves day-to-day loan visibility for the registrar's office and resolves Session 1 ambiguities on approval authority (head of registrar's office) and extension notice (confirmed at ≥30 days before return date).
