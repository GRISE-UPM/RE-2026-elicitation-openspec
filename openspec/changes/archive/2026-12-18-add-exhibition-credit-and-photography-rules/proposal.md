# Proposal

## Why

In Interview 2, Elena stated two institutional exhibition obligations that were not captured in Session 1: the lending museum must be credited in both the exhibition and its catalogue, and explicit permission is required for taking photographs of a lent artwork. Tracking these obligations on each loan prevents overlooked attribution and unauthorized photography.

## What Changes

- Require recording and confirming the borrower's obligation to credit the lending museum in both the exhibition and its catalogue.
- Track explicit photography permission status for each lent artwork before photography is authorized.

## Capabilities

### New Capabilities

<!-- None -->

### Modified Capabilities

- `loan-requests`: Add exhibition/catalogue credit obligations and photography permission tracking.

## Impact

- Updates `openspec/specs/loan-requests/spec.md`.
- Used by registrar staff and curators reviewing exhibition obligations for active loans.
- Explicitly records the granting party and usage scope on photography permissions so both borrower-side and lending-museum photography authorizations are auditable.
