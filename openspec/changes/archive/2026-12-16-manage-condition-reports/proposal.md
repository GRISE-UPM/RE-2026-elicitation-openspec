# Proposal

## Why

Museum staff need consistent evidence of an artwork's condition before dispatch and after return, timely borrower damage reports, and reliable follow-up for missing paperwork. A dedicated condition-report workflow will reduce disputes and prevent overdue loan documentation from going unnoticed.

## What Changes

- Add pre-loan and post-return artwork condition reports tied to a specific outgoing loan.
- Add conservator comparison and sign-off for pre-loan and post-return condition evidence.
- Require the borrower to notify the museum of damage within 24 hours of discovery.
- Add automatic reminders for incomplete paperwork and condition reports.
- Preserve timestamps and reviewer history for reports, damage notifications, and reminders.

## Capabilities

### New Capabilities
- `loan-condition-reports`: Manage pre-loan/post-return condition evidence, conservator comparisons, 24-hour borrower damage notifications, and automated paperwork/report reminders.

### Modified Capabilities

None.

## Impact

- Outgoing loan records and condition-report attachments
- Conservator review and comparison workflow
- Damage notification logging and timestamped damage reports
- Reminder scheduling and notification delivery
- Pending-paperwork/report views and audit history

### Assumptions

- Borrowers notify the museum externally upon discovering damage, and authorized museum staff record the discovery time and notification receipt time in the system.
- The 24-hour damage notification period begins when the borrower discovers or reasonably should have discovered the damage, using the museum's configured timezone.
- A reminder is considered automatic when the system creates and schedules it without manual staff action.
- Pending paperwork and reports continue to generate reminders until the required item is complete or the item is cancelled according to museum process.
