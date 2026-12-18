## Why

The rules about damage reports and restoration are written twice: in `loan-damage` and in `loan-return-inspection`. They say almost the same thing with small differences (the twenty-four hours start when the borrower "discovers" the damage in one and "notices" it in the other), so a future change to one could leave the other out of date.

## What Changes

- Remove from `loan-return-inspection` the requirements "Damage report within twenty-four hours" and "Restoration of a damaged work".
- Keep these rules only in `loan-damage`, which is the more complete version: it records the moment of discovery and the moment of reporting, and covers damage found on return that the borrower did not report.
- The rest of `loan-return-inspection` (registering the return, the conservator's check and the late fee) stays as it is.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `loan-return-inspection`: two requirements are removed because `loan-damage` already specifies them.

## Impact

No change in behaviour: everything the removed requirements said is still required by `loan-damage`. The purpose text of `loan-return-inspection` still mentions damage reports and is not changed by this delta.

## Assumptions

- `loan-damage` is the version to keep because it is more detailed, not because the client preferred it.

## Open Questions

- The client never said from when the twenty-four hours are counted. `loan-damage` assumes the moment the borrower discovers the damage.
