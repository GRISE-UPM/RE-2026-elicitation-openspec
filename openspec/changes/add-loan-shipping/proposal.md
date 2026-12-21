# Proposal

## Why

Valuable works must travel safely and with the right care for their value. Elena explained who carries a loan, when a courier goes with it and which works need climate-controlled crates.

## What Changes

- The museum keeps a list of approved fine-art carriers. Each loan's carrier must come from that list.
- A work worth more than €100,000 travels with a courier from the museum.
- A work worth more than €200,000 travels in a custom climate-controlled crate. Only those works do.
- Each loan records its shipment date and its return date. A work cannot leave without its loan's carrier, and without a courier or a climate crate when its value calls for one.

## Capabilities

### New Capabilities

- `loan-shipping`: approved carriers, couriers, crates and shipment dates for each loan.

### Modified Capabilities

None. The return date already recorded with each request (`loan-requests`) stays as it is. The new departure checks sit beside the condition report check in `loan-condition`, which does not change.

## Impact

- Uses each work's value from the collections catalogue, as `update-loan-approval` and `add-loan-insurance-and-fees` do.
- The courier is a museum user (`users`).
- Transport costs stay in `loan-fees` (`add-loan-insurance-and-fees`), paid by the museum.
- Open questions, such as who keeps the carrier list and whether the shipment date is planned or actual, are in `openspec/questions-interview-2.md`.
- Users: registrar's office staff, who arrange shipping.

## Rollback Plan

Turn off the shipping departure checks and hide the shipping screens. Recorded carriers, couriers, crates and dates stay in the database. No other behaviour changes.
