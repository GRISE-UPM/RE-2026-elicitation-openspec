# Design

## Context

Greenfield: the repository holds no code yet. The `loan-requests` design (archived change `2026-12-15-add-loan-requests`) sets out the domain core: a loan request lists works by inventory number and has a status (`pending`, `approved`, `refused`), and lending rules are separate named checks that run before anything is recorded. `loan-extensions` and `loan-insurance` follow the same pattern. `loan-insurance` refers to the dates a work leaves and returns, but nothing records them yet. This change adds them, together with condition reports. The behaviour to build is in `specs/condition-reports/spec.md`; motivation, assumptions and open points are in proposal.md.

## Goals / Non-Goals

**Goals:**
- Departure and return are recorded per work of an approved loan, so condition reports, insurance dates and the rest period all read the same facts.
- Condition reports, return comparisons and damage reports follow the check-then-record pattern of the other capabilities.
- "Late" for damage reports and "resting" for returned works are computed from recorded timestamps, not stored, so they never go stale.
- The twenty-four-hour and forty-eight-hour limits are named constants next to the six-month, three-month and ten-thousand-euro limits.
- Acceptance tests mirror the spec scenarios one to one.

**Non-Goals:**
- Arrival at the borrower and shipping between museums. Only leaving and coming back to the Riverside Regional Museum are recorded.
- What follows a damage report or a "changes found" comparison: insurance claims, restoration, early return (proposal.md - Open Questions 4 and 6).
- Photographs, checklists or signatures on condition reports (Open Question 2).
- Restricting actions to conservators or curators by role, user interface, notifications and authentication, as for the other capabilities.

## Decisions

### A work's movement on a loan is one record with two timestamps
Each work of an approved loan gets a movement record: `left at` and `back at`, each empty until recorded. Recording departure checks that a departure condition report exists. Recording the return checks that the work has left. The timestamps include the time of day, because the rest period is counted in hours.
- *Alternative*: a status field (`in museum`, `away`, `back`). Rejected: the rest period and late checks need the times anyway, and the status can be derived from them.
- `loan-insurance` can read its departure and return dates from this record later. This change does not touch insurance checks.

### Condition reports belong to the work on that loan
A departure report holds the loan, the work, the date and time, the conservator's name and the description. The return comparison holds the outcome (`no change` or `changes found`), the description of the changes when there are any, the date and time and the conservator's name. Both are tied to the work *on that loan*, because the same work can be lent again. Recording a departure report again before departure replaces the earlier one. After departure the report is frozen, so the comparison is always made against what was on file when the work left.
- *Alternative*: one condition history per work across loans. Rejected for now: the client spoke only of comparing the work on its return with its departure report.

### Damage reports store the discovery time and the report time
A damage report holds the loan, the work, the time the borrower states it discovered the damage, the time the report is recorded, and the description. "Late" is computed as `reported at − discovered at > 24 h`, so exactly twenty-four hours is on time. It can be recorded only while the work has left and is not back. A late report is still recorded; the borrower receives the reminder message with the confirmation.

### "Resting" is computed from the return time
A returned work is resting while `now < back at + 48 h`. "Put back on display" is a guarded operation that refuses while the work is resting and gives the time the rest ends. The display state of works outside loans is not modelled further: the operation only records that the work is on display.

## Risks / Trade-offs

- [The twenty-four hours may run from another moment than discovery (Open Question 3)] → The start time is one field of the damage report and one comparison in the late check. Changing it does not change the model.
- [The rest may start when the comparison is made, or the comparison may be required before display (Open Question 5)] → The rest end is computed in one place. Reading the comparison time instead, or adding a "comparison recorded" guard, is local to the display operation.
- [Anyone can record condition reports while roles are not modelled] → The conservator's name is stored on each report, so it is traceable. A role guard can be added when authentication arrives.
- [A frozen departure report cannot correct a typing mistake after departure] → Accepted for now. A correction note can be added later without changing the frozen report.
