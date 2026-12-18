# Tasks

## 1. Late fee

- [ ] 1.1 Calculate the calendar days between the return date in force (after any approved extension) and the date the work came back (design D2, D3), and verify with tests for early, on-time, late and extended loans
- [ ] 1.2 On registering a return, record per work the days of delay and a fee of one hundred euros per day (design D1, D4), and verify with tests the scenarios of "Late fee for a work returned after its return date"

## 2. Integration

- [ ] 2.1 Register a loan of two works, return one on time and one four days late, and verify that only the second has a fee, of four hundred euros

## Workflow follow-up

- Confirm decisions D1 and D4 in `design.md` with the head of the registrar's office.
- Archive the change with `/openspec-archive-change` once it is reviewed, and commit the result.
