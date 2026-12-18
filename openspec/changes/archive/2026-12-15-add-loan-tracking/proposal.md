# Proposal

## Why

Once a loan is approved, its works leave the building and are gone for months. Today, the only way to know where a work is, or whether it can be lent or hung, is to look through paper files and spreadsheets or to ask the registrar's office. Borrowers ask by email how their requests stand. Return dates are easy to miss when they live in a spreadsheet. The museum needs one place that shows where each lent work is and whether each work is available, that lets borrowers check their own loans, and that warns the registrar's office in time to prepare each return. Elena's measure of success a year from now: no more paper files and spreadsheets, faster answers to requests, and always knowing where each work is.

## What Changes

- Museum staff can look up any work of the collection and see where it is: in the museum, travelling to the borrower, or at the borrower (with the borrower's name and the loan's return date).
- Museum staff can see whether a work is available or is out on loan.
- A borrowing institution can see the status of each of its loans and the loan's return date. It sees only its own loans.
- Thirty days before the return date of each approved loan, the registrar's office is reminded that the loan is due back. When an approved extension changes the return date, the reminder follows the new date.

## Capabilities

### New Capabilities
- `loan-tracking`: Shows where each lent work is, whether a work is available, and the status of a borrower's loans. Also reminds the registrar's office before each return date.

### Modified Capabilities
<!-- None: the rules in `loan-requests`, `loan-extensions`, `loan-insurance`, `condition-reports` and `loan-transport` do not change. Tracking only reads what those capabilities record. -->

## Impact

- Reads the status, works and return date of each loan from `loan-requests`, and the new return date of an approved extension from `loan-extensions`.
- Reads the movement record of each work: the date it left the museum and the date it was back (`condition-reports`), and the date it arrived at the borrower (used by `loan-insurance`).
- People involved: museum staff (the three people of the registrar's office, the four curators, the conservator and the director, who oversees everything), who look up works; borrowing institutions, which follow their loans; and the registrar's office, which receives the reminders.
- Replaces searches through paper files and spreadsheets, and email questions from borrowers about how their loans stand.

## Assumptions

The client did not state these points. Those marked **(in spec)** are needed to make a stated rule testable, so the specs rely on them. Change the specs if Elena answers otherwise. The others stay out of the specs until confirmed.

- **(in spec)** A work's whereabouts come from its movement record. A work is "in the museum" until it is recorded as having left. It is "in transit to the borrower" from the time it leaves until it is recorded as arrived at the borrower. It is "at the borrower" from its arrival until it is recorded as back in the museum. Once back, it is "in the museum" again.
- **(in spec)** The arrival of a work at the borrower is recorded. `loan-insurance` relies on that date but does not say who records it (see Open Question 2).
- **(in spec)** A work is "on loan" (not available) from the time it leaves the museum until it is recorded as back. At all other times it is "available".
- **(in spec)** The borrower sees the status of each loan request ("pending", "approved" or "refused") and its return date. It does not see other borrowers' loans.
- **(in spec)** The reminder is given on the day that falls thirty days before the return date, once per return date. If an approved extension changes the return date, the reminder follows the new date.
- Nothing is recorded for the journey back. A work stays "at the borrower" until it is recorded as back in the museum (see Open Question 1).
- A work that is promised to an approved loan but has not left yet is still shown as available (see Open Question 3).
- A work that is resting after its return (`condition-reports`) is shown as available, because resting only affects putting it back on display (see Open Question 4).
- The reminder is given even if some works of the loan are already back (see Open Question 6).
- The specs say who sees each lookup and reminder, but they do not yet stop anyone else from seeing them.

## Open Questions

To confirm with Elena:

1. Should the system also record when a work leaves the borrower and show it as "travelling back to the museum"? Are other places needed, such as storage, the conservation workshop or another venue of a touring exhibition?
2. Who records that a work has arrived at the borrower: the registrar's office, the courier, the carrier or the borrower?
3. What does "available" mean for you: not out of the museum right now, or also not promised to any approved loan for the dates someone is asking about? Should the system warn when a loan request asks for a work that is already on loan, or promised to another loan, for overlapping dates?
4. Is a work that is resting after its return, or on display in the museum, "available"?
5. What exactly should a borrower see about its loans: only the status of its requests and the return date, or also extension requests, the carrier, the condition reports, and where each work is during transport?
6. Who in the registrar's office receives the reminder, and how: in the system, by email, or both? Should there be further reminders (for example, seven days before, or when the return date passes without the works coming back)? Is a reminder still needed if all the works are already back?
7. Is the borrower also reminded of the return date?
8. If an extension is approved fewer than thirty days before the new return date, should the reminder be given straight away?
9. Elena said the system should also handle works that other institutions lend to the museum. Which of these tracking needs apply to incoming loans? (Out of scope of this change; to explore in interview 2.)
