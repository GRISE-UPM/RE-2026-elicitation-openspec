# Proposal

## Why

The current specification allows condition reports and photographs to be stored, but it does not define who prepares each report or when the reports are used during the loan lifecycle. This change adds the confirmed responsibilities and timing for pre-shipment, arrival, and return, while keeping the report as part of the loan agreement.

## What Changes

- Record that the conservator prepares a condition report with photographs before the artwork is shipped.
- Record that the borrower prepares a condition report with photographs when the artwork arrives.
- Record that the conservator compares the returned artwork with the pre-shipment condition report.
- Record that the condition report is part of the loan agreement.
- Do not introduce a separate return condition report; the return check is explicitly based on comparison with the pre-shipment report.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `loan-documents`: Add the confirmed condition-report participants, timing, photographs, loan-agreement association, and return comparison behavior.

## Impact

- Affects the loan documents specification and any later implementation of condition-report creation and retrieval.
- Requires the system to distinguish reports by preparation role and lifecycle event: conservator pre-shipment report, borrower arrival report, and conservator return comparison.
- No external integrations or new implementation components are inferred by this proposal.
