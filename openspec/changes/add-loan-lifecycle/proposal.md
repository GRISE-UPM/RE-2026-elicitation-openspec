# Proposal

## Why

The museum needs a consistent loan lifecycle record that tracks dates, parties, artwork, condition, and progress through extensions and returns.

## What Changes

- Add loan records containing start and return dates, borrower, artwork barcode, condition report, and lifecycle status.
- Limit the initial loan duration to at most six months.
- Support one extension of up to three months with committee approval.
- Allow extension requests after the return date.
- Charge 100 euros per day for late returns.
- Preserve unresolved rules about the maximum total loan duration and whether retrospective extension fees apply.

## Capabilities

### New Capabilities
- `loan-lifecycle`: Maintain loan records and lifecycle activities including duration, extensions, committee approval, status, condition, and late returns.

### Modified Capabilities
- None.

## Impact

- Adds the `loan-lifecycle` OpenSpec capability and its requirements.
- No implementation code or external systems are affected by this planning change.
