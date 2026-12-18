# Proposal

## Why

Returned artworks need a consistent closeout process that detects condition changes, assigns responsibility for damage or loss, and charges for late returns.

## What Changes

- Compare a returned work with the pre-loan condition report.
- Require borrowers to report damage within 24 hours.
- Define borrower-controlled restoration paid by the borrower's insurer.
- Replace lost works with an equivalent work.
- Charge 100 euros per day for late returns.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `loan-request-management`: Add return inspection, damage reporting and restoration, loss replacement, and late-return charge rules.

## Impact

This change affects loan closeout and incident handling. It introduces a 24-hour damage-report deadline, insurer-funded restoration, equivalent replacement for lost works, and daily late-return charges.

## Open questions (not confirmed in interview 2)
- Is the 100 euro late fee the same for any work value? (The assistant flagged it as possibly too low for high-value works; Elena did not answer.)
- Who decides that a replacement work is "equivalent"?
- The 24 hours count from when: the damage, the discovery or the return?
- What does the museum record when a loan is closed? (Elena did not answer.)