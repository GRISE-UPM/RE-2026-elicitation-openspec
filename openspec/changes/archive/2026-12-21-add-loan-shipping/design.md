# Design

## Context

Departure is blocked when a work has no condition report, and `add-loan-insurance-and-fees` adds an insurance check in the same place. Loans already carry a return date. Work values come from the catalogue and are not copied. No code exists yet; these choices guide it.

## Goals / Non-Goals

**Goals:**
- Add the shipping checks to the same departure check, one rule each.
- Reuse the return date already on each loan.

**Non-Goals:**
- Tracking works while they travel.
- Booking carriers or exchanging data with them.
- Crate building, sizes or climate settings.

## Decisions

- **Carriers in their own table.** Name plus an active flag. Removing a carrier clears the flag, so loans that used it keep their record. Alternative: free text on the loan. Rejected: the list check would not be possible.
- **Carrier and shipment date on the loan; courier and crate on each work of the loan.** The value rules apply per work, so the courier and crate do too. Alternative: one courier per loan. Rejected: a loan can mix cheap and valuable works.
- **Shipment date is the planned date.** The actual departure is already recorded per work in `loan-condition`. Alternative: copy the actual date to the loan. Rejected: it duplicates data.
- **Departure check as a list of rules.** Condition report, insurance, carrier, courier and crate each return a reason when they fail; the first failure is shown. Alternative: one long function. Rejected: harder to test one rule at a time.

## Risks / Trade-offs

- [A work's catalogue value changes after its crate is recorded] → The crate and courier rules use the value at departure time.
- [The catalogue cannot be reached at departure] → Refuse the departure and say why, as the insurance check does.
- [A courier is also needed on the way back] → Not covered; see the open questions.

## Migration Plan

- New tables and columns only; existing loans have no carrier, shipment date, courier or crate.
- Loans already out on loan are not checked again.
- Rollback: see proposal.md, Rollback Plan.
