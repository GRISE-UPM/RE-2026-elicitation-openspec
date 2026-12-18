
# Proposal

## Why

The second client interview identified an additional condition report prepared by the borrower when the artwork arrives at the borrowing institution. The condition-management specification needs to include this report while preserving the existing pre-departure report and return condition comparison.

## What Changes

- Require the borrower to prepare a condition report containing photographs upon artwork arrival.
- Support recording the arrival report and its photographs, associated with the corresponding artwork and loan.
- Clarify that the conservator uses the pre-departure condition report when inspecting the returned artwork.
- Preserve the existing pre-departure condition report requirement.

## Capabilities

### New Capabilities

- None.

### Modified Capabilities

- `condition-management`: Add the borrower's arrival condition report and clarify the pre-departure report as the reference for return comparison.

## Open Questions

- How are the pre-departure and borrower arrival condition reports used together?
- How soon after arrival must the borrower send the condition report to the museum?
- Who reviews the borrower's arrival condition report?
- What happens if the arrival report identifies damage caused during transportation?

## Impact

- Updates the existing `condition-management` capability.
- Adds the borrower arrival condition report requirement.
- Preserves the existing pre-departure report.
- Clarifies the return condition comparison requirement.
- No other existing condition, damage-notification, restoration, or rest-period requirements are changed.
- No implementation code is affected.
