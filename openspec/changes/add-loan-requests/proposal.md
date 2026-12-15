# Proposal

## Why

The museum currently relies on emails, paper files, and spreadsheets to manage incoming artwork loan requests. This makes information difficult to maintain and can lead to delays and mistakes.

The museum needs a system to support the management of incoming loan requests while applying its borrower eligibility and advance-notice rules.

## What Changes

- Record incoming artwork loan requests and make them available for museum staff to review.
- Check whether borrowers are museums, foundations, or public institutions.
- Check whether requests reach the museum at least thirty days before the exhibition opening.

## Capabilities

### New Capabilities

- `loan-requests`: Recording and reviewing incoming artwork loan requests against borrower eligibility and advance-notice rules.

### Modified Capabilities

None.

## Impact

This is a greenfield specification with no existing implementation or specifications. A future implementation will need to support request storage, staff review, and verification of borrower eligibility and advance notice.

## Open Questions

- What additional information and documents must a loan request contain?
- Are the thirty days calendar days or working days?
- How should late or ineligible requests be handled?
- How does the thirty-day advance-notice rule relate to the approximate sixty-day request review period mentioned by the registrar?