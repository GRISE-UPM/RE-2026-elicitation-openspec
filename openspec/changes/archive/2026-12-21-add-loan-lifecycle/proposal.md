# Proposal

## Why

Loans require controlled end-to-end lifecycle management after approval and preparation, including extensions, damage, return inspection, display restrictions, and closure.

## What Changes

- Add one-time committee-approved loan extensions with a maximum duration of three months.
- Preserve conflicting extension-deadline information as an unresolved policy question.
- Add damage reporting by borrowers within 24 hours.
- Add conservator comparison of returned artwork condition with the pre-departure report.
- Add a 48-hour rest period before returned artwork may be displayed.
- Add registrar-managed loan closure while reusing existing artwork-location and artwork-loan-history capabilities.

## Capabilities

### New Capabilities

- `loan-lifecycle-management`: Manage extensions, damage reports, return processing, display rest periods, and registrar closure.

### Modified Capabilities

- None.

## Impact

This greenfield change requires lifecycle state records, extension decisions, damage reports, return condition comparisons, display-rest tracking, and closure records. It will invoke rather than duplicate the existing `artwork-location` and `artwork-loan-history` behaviors.
