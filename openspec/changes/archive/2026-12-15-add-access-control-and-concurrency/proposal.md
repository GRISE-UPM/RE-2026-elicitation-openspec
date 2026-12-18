# Proposal

## Why

Paper files and local spreadsheets prevent multiple museum staff from working on loan records simultaneously without overwriting each other's changes. Elena explicitly requested a system accessible to all nine internal users at once, with shared baseline permissions, curator visibility into loan history and condition reports, and director override authority.

## What Changes

- Support simultaneous authenticated access by up to 9 concurrent internal museum users (3 registrar staff, 4 curators, 1 conservator, and 1 director) with conflict detection on concurrent edits.
- Provide shared baseline permissions across internal roles while tailoring access to curator loan-history/condition-report viewing, conservator inspections, registrar management, and director review.
- Allow the director to override standard permissions with full audit logging.

## Capabilities

### New Capabilities

- `access-control`: Multi-user concurrency, conflict detection, internal museum user roles and baseline permissions, and auditable director permission overrides.

### Modified Capabilities

<!-- None -->

## Impact

- Cross-cutting security and concurrency layer governing `artwork-catalog`, `loan-requests`, `loan-insurance`, and `conservation-and-transport`.
- Directly affects all 9 museum users (3 registrar's office staff, 4 curators, 1 conservator, 1 director).
- Open item from Session 1 to confirm in Session 2: exact scope of permissions shared across roles versus restricted to specific roles, and the exact list of actions subject to director override.
