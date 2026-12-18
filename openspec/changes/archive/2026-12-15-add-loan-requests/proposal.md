# Proposal

## Why

The registrar's office currently tracks loan requests, dates, and extensions manually across paper files and spreadsheets, leading to delays and scheduling errors. A structured loan request workflow with complete history and email/calendar linkage directly addresses Elena's goals of faster responses, fewer date mistakes, and clear tracking of every loan.

## What Changes

- Register incoming artwork loan requests with borrowing institution, requested artwork, exhibition opening date, and planned return date.
- Validate advance notice before exhibition opening and track the 60-day review window and approval decision.
- Enforce the 6-month maximum initial loan duration.
- Support a single committee-approved loan extension of up to 3 months.
- Maintain a complete chronological loan history for every artwork and loan.
- Integrate with museum email and calendar systems to link loan requests and key deadlines.

## Capabilities

### New Capabilities

- `loan-requests`: Loan request intake, review and approval workflow, duration and extension rules, audit history, and email/calendar deadline linkage.

### Modified Capabilities

<!-- None -->

## Impact

- References artworks managed by `artwork-catalog`.
- Integrates with museum email and calendar systems.
- Used by registrar staff, the director, curators (history viewing), and the committee (extension decisions); indirectly affects borrowing museums.
- Open items from Session 1 to confirm in Session 2: minimum advance notice (30 vs. 90 days given the 60-day review period), exact approval split between head of registrar's office and director, whether extensions require 30-day advance notice or may be requested after the return date, and whether travelling exhibitions may exceed the 6-month duration cap.
