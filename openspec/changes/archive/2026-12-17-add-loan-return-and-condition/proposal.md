# Proposal

## Why

Loaned works can be damaged away from the museum. The museum needs a record of each work's condition before it leaves, quick news of any damage, a check when it returns, and a rest period before it is shown again.

## What Changes

- A condition report is made for each work before it leaves on loan.
- A work cannot leave without a condition report.
- The borrower reports any damage within twenty-four hours. The registrar's office records the report.
- When the work returns, the conservator compares it with its condition report and records the result.
- A returned work rests for forty-eight hours before it can go on display again.

## Capabilities

### New Capabilities

- `loan-condition`: Condition reports before departure, damage reports from borrowers, and the conservator's check on return.
- `loan-returns`: Recording a work's return and the rest period before it goes back on display.

### Modified Capabilities

None. There are no main specs yet.

## Impact

- Users: registrar's office staff, who record the damage reports borrowers send; the conservator, who checks returned works; museum staff, who send works out and put them on display.
- Depends on `add-loan-requests`: works leave only on an approved loan.

## Rollback Plan

Turn off the new checks. Works can then leave and go on display without them. Reports already made are kept.
