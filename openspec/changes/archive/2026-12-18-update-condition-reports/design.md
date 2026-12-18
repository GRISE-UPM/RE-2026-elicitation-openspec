# Design

## Context

Greenfield: the repository holds no code yet. The archived change `2026-12-15-add-condition-reports` designed a departure condition report tied to the work on a given loan (loan, work, date and time, conservator's name, description), frozen once the work leaves; a return comparison (`no change` or `changes found` with a description); and damage reports with discovery and report times. It left photographs and what follows damage out of scope and did not restrict actions by role. `loan-insurance` already distinguishes the borrower from the museum's staff when values are set. This change adds photographs to the departure report and a restoration record (see proposal.md - Why). The behaviour to build is in `specs/condition-reports/spec.md` of this change.

## Goals / Non-Goals

**Goals:**
- Photographs are one more check on the departure report, in the same check-then-record pattern.
- "Damaged on the loan" is computed from facts already recorded (damage reports and the return comparison), not stored as a separate flag.
- Restoration costs are visible per loan to the registrar's office, attributed to the borrower's insurer.

**Non-Goals:**
- Handling the insurance claim, its payment or a shortfall (proposal.md - Open Question 5).
- Who pays when the work needed no insurance (Open Question 2).
- Image processing: size limits, formats, thumbnails, storage location.
- Outside restorers and insurer approval of estimates (Open Questions 6 and 7).

## Decisions

### Photographs are attachments of the departure report
A departure report holds a list of photographs (each a stored file with its file name and the time it was added). The "Photographs included" check passes when the list holds at least one photograph; otherwise the report is not recorded and the message is "a condition report must include photographs of the work". The photographs are frozen with the report when the work leaves, so the return comparison shows the same photographs.
- *Alternative*: a separate photo record per work, shared across loans. Rejected: the condition must be the one at departure on that loan, as for the description.

### "Damaged on the loan" is derived
A work is damaged on a loan when at least one damage report exists for that work on that loan, or its return comparison on that loan is `changes found`. The restoration operation checks this before recording. A damage report flagged as late still counts.
- *Alternative*: a "damaged" status the conservator sets by hand. Rejected: it would duplicate facts already on file and could disagree with them.

### Restoration is a record per work and loan, guarded by the conservator role
A restoration holds the loan, the work, the conservator's name, the date, the description of the work done and the cost in euros. Several restorations may exist for one work on one loan. Recording is restricted to the `conservator` role (the museum's conservator); any other role, including the borrower, is refused with "a damaged lent work is restored by the museum's conservator". This is the first role guard in `condition-reports`; the other operations of the capability stay unguarded as before.

### Payer is derived from the loan
The cost is shown as payable by "the insurer of <borrowing institution>", read from the loan's borrower at display time. The insurer's own name is not stored, because `loan-insurance` records certificates per work but not an insurer field the restoration could rely on, and a work below ten thousand euros has no certificate at all.
- *Alternative*: copy the insurer from the work's accepted certificate. Deferred until Open Question 2 is answered and certificates carry the insurer's name.

## Risks / Trade-offs

- [Departure reports recorded before this change have no photographs (Open Question 3)] → The photo check runs only when a report is recorded. Existing reports stay valid; if Elena requires photographs for them, a check can be added to the departure operation.
- [Large photo files] → Stored outside the report record and referenced by it; size limits are left to implementation.
- [A work below ten thousand euros has no insurer] → The cost is still shown as payable by the borrower's insurer, as the client stated; Open Question 2 may change the payer for those works.
- [Role check without real authentication] → Same as for loan requests: the role is one guard and can later be tied to named staff.
