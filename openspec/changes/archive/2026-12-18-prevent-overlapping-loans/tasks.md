# Tasks

## 1. Overlap check at approval

- [ ] 1.1 Detect whether two loan periods, start and return dates included, share at least one day (design D1, D2), and verify with tests for separate periods, overlapping periods and periods that touch on one day
- [ ] 1.2 Refuse the head's approval when any work of the loan has an overlapping approved loan, naming the work and the loan, and ignore pending and rejected requests (design D3), and verify with tests the scenarios of "A work is lent only once at a time"

## 2. Integration

- [ ] 2.1 Approve one loan of a work, then try to approve an overlapping one and a later one, and verify that only the later one is approved

## Workflow follow-up

- Confirm decision D2 in `design.md` with the head of the registrar's office.
- Archive the change with `/openspec-archive-change` once it is reviewed, and commit the result.
