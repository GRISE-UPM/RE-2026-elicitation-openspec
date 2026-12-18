# Proposal

## Why

The specs say when each loan must come back (`loan-requests`, `loan-extensions`) and remind the registrar's office thirty days before that date (`loan-tracking`), but nothing happens when the works come back late. The client has said that when the works of a loan come back after the loan's return date, the borrower is charged a late fee of one hundred euros for each day of delay.

## What Changes

- **New rule**: when a work of a loan is recorded as back in the museum after the loan's return date, the system charges the borrowing institution a late fee of 100 euros for each day of delay of that work.
- The days of delay are counted from the loan's return date to the day each work is recorded as back. Works back on or before the return date cause no late fee.
- The return date used is the loan's current return date, so an approved extension moves it (`loan-extensions`). A pending or refused extension does not.
- The registrar's office sees, for the loan, the days of delay of each late work, the late fee and the borrowing institution charged.
- Unchanged: the return date, extensions, the thirty-day reminder, the return condition comparison and the rest period.

## Capabilities

### New Capabilities
- `late-return-fees`: late fee charged to the borrowing institution when the works of a loan come back after the loan's return date, one hundred euros for each day of delay.

### Modified Capabilities
<!-- None. -->

## Impact

- People involved: the borrowing institution pays a late fee when it sends the works back late. The registrar's office sees the fee of each late loan. Recording a work as back (`loan-tracking`) now also decides whether a fee is due.
- `loan-tracking` is not changed: the fee reads the date the works are recorded as back and the loan's return date, both already recorded there.
- `loan-extensions` is not changed: an approved extension already changes the loan's return date, so the fee follows it.
- `condition-reports` is not changed. The late fee is separate from the restoration cost payable by the borrower's insurer.
- `loan-requests`, `loan-insurance` and `loan-transport` are not changed.

## Assumptions

The client did not state these points. They are assumed for this proposal and kept out of the specs where possible.

- **(in spec)** The late fee is charged per work: Elena said "If a work comes back late, we charge one hundred euros per day." A loan of three works that come back two days late costs 600 euros (Open Question 1).
- **(in spec)** A day of delay is each calendar day after the return date up to and including the day the works are recorded as back. Works back on 1 September for a return date of 1 September are on time; back on 2 September they are one day late (Open Question 2).
- **(in spec)** When the works of a loan come back on different days, each work's delay is counted separately (Open Question 3).
- **(in spec)** The fee of a work is charged when that work is recorded as back. The system does not show a fee growing day by day while a work is still away (Open Question 4).
- The system records the amount charged; it does not invoice the borrower, take payment or record whether the fee has been paid (Open Question 5).
- No upper limit, grace period or waiver applies (Open Question 6).
- "Back" means recorded as back in the museum by the registrar's office, as in `loan-tracking`, not the date the works left the borrower.

- Elena stated the fee three times in interview 2 ("If a work comes back late, we charge one hundred euros per day", "There is a late fee of one hundred euros per day"). The interview assistant warned that "a fixed daily fee may be too low for high-value works"; asked whether the amount is the same whatever the value of the work, Elena only repeated the rule. The spec keeps a flat one hundred euros per day.

## Open Questions

To confirm with Elena:

1. Is the fee one hundred euros per day for each work that comes back late, or for the whole loan? Is it the same for every work, whatever its value?
2. If the works are due back on 1 September and arrive on 2 September, is that one day of delay? Does a weekend or a public holiday count?
3. When the works of a loan come back on different days, which day counts: the last work, or each work separately?
4. Should the registrar's office or the borrower see the fee building up while the works are still away after the return date?
5. Who sends the bill to the borrower, and should the system record whether and when the fee has been paid?
6. Is there a maximum fee, a few days of grace, or a case where the fee is waived (for example a delay caused by the carrier, or an extension that was asked for but not yet decided)?
7. Should the borrower see the late fee among its loans, and be warned of the fee when its return date passes?
