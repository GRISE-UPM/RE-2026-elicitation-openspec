# Proposal

## Why

Interview 1 left open whether a condition report includes photographs (Elena mentioned them in an answer she later corrected), and what the museum does when a lent work is damaged; the specification recorded restoration and insurance claims as out of scope. Interview 2 settled both points. The conservator's condition report made before a work ships includes photographs. When a lent work is damaged, the museum's own conservator restores it, and the borrower's insurer pays for the restoration.

## What Changes

- **BREAKING** A departure condition report must include photographs of the work as well as the description of its condition. In the requirement "Conservator records a condition report before a work leaves", a report without photographs is no longer recorded, and the conservator is told why. Departure reports already on file without photographs are discussed in Open Question 3.
- **New rule**: when a lent work is damaged, the museum's conservator restores it. The system records the restoration of a damaged work of a loan; it accepts it only from the museum's conservator, not from the borrower or a restorer it chooses.
- **New rule**: the borrower's insurer pays for the restoration. The system records the cost of each restoration and shows it as payable by the borrower's insurer.
- Unchanged: the departure report is still required before a work leaves, the return comparison, the twenty-four hours to report damage and the forty-eight-hour rest.

## Capabilities

### New Capabilities
<!-- None. -->

### Modified Capabilities
- `condition-reports`: "Conservator records a condition report before a work leaves" requires photographs; two new requirements, "Museum's conservator restores a damaged lent work" and "Borrower's insurer pays for the restoration".

## Impact

- People involved: the conservator must take photographs for every departure report and records the restorations of damaged lent works; borrowers can no longer have a damaged work restored by someone else; the registrar's office sees which restoration costs the borrower's insurer must pay.
- `loan-insurance` is not changed: it already requires that a lent work worth ten thousand euros or more is insured by the borrower, from departure until return, with the museum as beneficiary. This change states what that insurance pays for when the work is damaged. What happens for a work below ten thousand euros, which needs no insurance, is Open Question 2.
- `loan-transport`, `loan-tracking`, `loan-requests` and `loan-extensions` are not changed. A work still cannot leave without its departure report, which now includes photographs.
- After archiving, the Purpose of `openspec/specs/condition-reports/spec.md` should mention photographs and the restoration of damaged works.

## Assumptions

The client did not state these points. They are assumed for this proposal and kept out of the specs where possible.

- **(in spec)** A lent work is "damaged" when the borrower has reported damage to it on that loan, or when the conservator's return comparison found changes. Restoration is recorded only for such a work.
- **(in spec)** "Includes photographs" means at least one photograph. No minimum number, view (front, back, details) or format is required.
- Photographs are required only for the departure condition report. The return comparison may include photographs but does not have to.
- The restoration record holds the conservator who did it, when it was done, a description of the work done and its cost in euros. The system records what the insurer must pay; it does not handle the claim or the payment itself.
- One damaged work on a loan may need more than one restoration; each is recorded with its own cost.
- Where the restoration takes place (at the museum after the work returns, or at the borrower) is not decided by the system.

- In interview 2 Elena first repeated that "the borrower writes the condition report with photographs when the work arrives", then corrected herself when asked: "Our conservator writes a condition report with photographs before every shipment." She also first said that "whoever the borrower chooses does the restoration", then corrected: "Our conservator does the restoration of any damage, and the borrower's insurer pays for it." The specs follow these corrections.

## Open Questions

To confirm with Elena:

1. How many photographs does a departure condition report need, and of what (front, back, details of existing damage)? Must the return comparison also include photographs?
2. Who pays for the restoration of a work worth less than ten thousand euros, which needs no insurance? The borrower itself?
3. Must departure reports already recorded without photographs be completed with photographs before their works leave?
4. Is the restoration always done after the work comes back, or can the conservator travel to the borrower? Must a damaged work come back early?
5. What if the insurer does not pay, or pays less than the cost? Does the borrower then pay the difference, and does the registrar's office follow the payment?
6. Can the museum ask an outside restorer when the conservator cannot restore the work (for example a specialist material)? Who chooses?
7. Does the conservator's estimate need the insurer's agreement before the restoration starts?
8. Elena said the conservator writes a report "before every shipment". Does that include the return trip, so that a report is also made (by the museum's courier or the borrower) before the work leaves the borrower?
