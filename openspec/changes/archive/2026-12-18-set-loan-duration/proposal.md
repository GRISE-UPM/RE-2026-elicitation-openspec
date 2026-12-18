# Proposal

## Why

The loan rules need to include the newly confirmed maximum duration of six months. The existing committee-approved extension rule remains in place, but the interview did not clarify whether the extension may extend the total loan duration beyond six months.

## What Changes

- Add a maximum duration of six months for an artwork loan.
- Retain the existing rule allowing one committee-approved extension of up to three months.
- Record as unresolved whether the six-month maximum includes the extension; do not assume either interpretation.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `loan-lifecycle`: Add the six-month loan-duration limit while preserving the separately stated extension rule.

## Impact

- Updates the `loan-lifecycle` specification and its duration and extension requirements.
- Affects future validation of loan durations and scheduled return dates. No application source or tests are present in this repository.
