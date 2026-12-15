# Proposal

## Why

The museum needs a way to manage incoming requests to borrow artworks while applying its eligibility and advance-notice rules.

## What Changes

- Record incoming artwork loan requests and make them available for museum staff to review.
- Restrict eligible borrowers to museums, foundations, and public institutions.
- Check that requests reach the museum at least thirty days before the exhibition opening.

## Capabilities

### New Capabilities

- `loan-requests`: Recording and reviewing incoming artwork loan requests against borrower eligibility and advance-notice rules.

### Modified Capabilities

None.

## Impact

This is a greenfield specification: no implementation or existing specifications are present. A future implementation will need request storage, a staff-facing review mechanism, and validation of borrower type and dates.
