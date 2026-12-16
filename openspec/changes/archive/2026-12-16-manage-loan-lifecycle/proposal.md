# Proposal

## Why

Approved outgoing loans need enforceable duration, insurance, transport, extension, late-return, and historical-record rules. Without a complete lifecycle, staff cannot consistently set deadlines, approve extensions, calculate overdue fees, or preserve evidence of an artwork's loan history.

## What Changes

- Add lifecycle tracking for approved outgoing artwork loans.
- Limit an initial loan to 3 months and require wall-to-wall insurance coverage plus borrower-arranged transport.
- Permit one committee-approved 3-month extension, including extensions requested or decided after the return date.
- Charge EUR 100 for each calendar day an artwork remains unreturned after the agreed return date.
- Retain a permanent historical record of loan duration, extension, insurance, transport responsibility, return, and late fees.

## Capabilities

### New Capabilities

None.

### Modified Capabilities
- `artwork-loans`: Extend approved-loan behavior with 3-month duration limits, coverage and transport requirements, committee extensions, late fees, returns, and historical records.

## Impact

- Loan lifecycle state and approved-loan data
- Insurance and transport obligation records
- Committee extension decisions and review permissions
- Return-date calculations and calendar-day overdue fee calculations
- Historical loan views and audit records

### Assumptions

- Three months is calculated as an exact calendar-month period from the approved start date, subject to the system's configured museum timezone.
- The return date is the agreed date through which the loan is permitted; late fees begin on the first calendar day after that date.
- A late fee is EUR 100 per calendar day until the artwork is recorded as returned, and partial calendar days are not prorated.
- Only the committee may approve the one permitted 3-month extension; each loan may receive at most one extension.
