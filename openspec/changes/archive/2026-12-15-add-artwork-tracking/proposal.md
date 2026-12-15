# Proposal

## Why

The registrar of the Riverside Regional Museum loses track of which artwork is where and when it was last seen, especially when several loans run at the same time. When a new loan request arrives for a work that is already on loan, the registrar has to search the paper files by hand, which causes delays.

## What Changes

- The system keeps, for every artwork of the museum, its current location.
- The system records when and where each artwork was last seen.
- The system keeps the history of each artwork's locations.
- When a loan request is registered, the system tells the registrar whether the requested artwork is already committed to another loan.

## Capabilities

### New Capabilities
- `artwork-tracking`: knowing at any moment where each artwork is, when and where it was last seen, its location history, and whether it is free to be lent.

### Modified Capabilities
<!-- None: greenfield project. -->

## Open points (to clarify in interview 2)

- Elena mentioned the artworks' "histories". It is not yet clear whether this means only past locations or also previous loans and conservation work. This change covers past locations only.

## Impact

New system; no existing code or specs are affected. The `loan-lifecycle` capability (separate change) will rely on this capability to know whether an artwork is already on loan.
