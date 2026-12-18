# Proposal

## Why

In Interview 2, Elena refined three conservation and transport rules that were incomplete or overly broad in Session 1: borrowing institutions must submit a formal facility report proving both climate control and room security; when an artwork arrives, the borrower writes an arrival condition report including photographs; and a museum courier is required only for artworks valued above €100,000 rather than for every shipment.

## What Changes

- Add recording and storage of the borrower's arrival condition report with photographs upon artwork arrival.
- Modify borrowing gallery verification to require a formal facility report demonstrating both climate control (temperature and humidity ranges) and room security before lending.
- Modify courier assignment so a museum courier is mandatory strictly for artworks valued above €100,000 and optional for works valued at €100,000 or less.

## Capabilities

### New Capabilities

<!-- None -->

### Modified Capabilities

- `conservation-and-transport`: Add borrower arrival condition reports with photographs; expand gallery verification to require a facility report covering climate control and room security; narrow mandatory courier accompaniment to works valued above €100,000.

## Impact

- Updates `openspec/specs/conservation-and-transport/spec.md`.
- Uses the insured valuation recorded in `loan-insurance` to evaluate both the €100,000 courier threshold and the €200,000 custom climate-controlled crating threshold.
- Directly affects the conservator, registrar staff, curators (viewing condition reports), and couriers.
- Notes the Interview 2 assistant warning that requiring a new facility report per small loan could cause delays; mitigated architecturally by allowing reuse of a current institutional facility report.
