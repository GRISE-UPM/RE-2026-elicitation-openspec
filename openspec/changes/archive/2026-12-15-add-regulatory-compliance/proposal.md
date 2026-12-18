# Proposal

## Why

Lending artworks outside the museum's region is governed by regional heritage law requiring official authorisation, and borrowing institutions' contact personnel have protected personal data. Enforcing both legal obligations directly in the system prevents illegal dispatches and unauthorized disclosure of personal information.

## What Changes

- Require a recorded regional heritage authorisation before any artwork can depart on a loan to a museum located outside the region.
- Protect borrowers' personal data through restricted access, encrypted storage/transmission, and controlled deletion or anonymization.

## Capabilities

### New Capabilities

- `regulatory-compliance`: Regional heritage law export authorisation enforcement and borrower personal data protection controls.

### Modified Capabilities

<!-- None -->

## Impact

- Gates loan dispatch in `loan-requests` and `conservation-and-transport` when the borrowing institution is outside the region.
- Applies data protection safeguards across borrower contact records linked to `loan-requests` and `access-control`.
- Open items from Session 1 to confirm in Session 2: whether extending an out-of-region loan requires a renewed heritage authorisation, and the museum's retention period for borrowers' personal data.
