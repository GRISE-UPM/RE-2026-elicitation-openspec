# Proposal

## Why

Today the head of the registrar's office alone approves a loan. Elena says every loan also needs the loans committee, and loans of very valuable works also need the director.

## What Changes

- **BREAKING** A loan request needs two approvals: the head of the registrar's office and the loans committee. Approval by the head alone no longer approves a loan.
- A loan request that names a work worth more than €100,000 also needs the director's approval.
- The request stays pending a decision until all the approvals it needs are given. A rejection by any of them rejects it.
- The loans committee is the director, one member of the registrar's office and one curator.
- The committee meets once a month. The system does not enforce the meeting dates; a committee member records the committee's decision.
- A loan shows as approved only once all its approvals are given.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `loan-decisions`: who approves a loan changes from the head alone to the head, the committee and, for works over €100,000, the director.
- `users`: the committee members are the director, one member of the registrar's office and one curator.
- `loan-tracking`: a loan is approved only when all its approvals are given.

## Impact

- Needs each work's value. Elena did not say where it is kept; see `openspec/questions-interview-2.md`.
- Open question: in interview 2 Elena gave three answers about who approves a loan: the curators, the loans committee and herself. The specs require the head and the committee (and the director above €100,000) until she confirms.
- The committee that decides extensions (`loan-extensions`) is taken to be the same loans committee. Its rules do not change.
- Loans approved by the head before this change stay approved.
- Open questions, such as how the committee reaches its decision and how the monthly meeting fits the thirty days' notice, are in `openspec/questions-interview-2.md`.
- Users: the head of the registrar's office, the committee members and the director.

## Rollback Plan

Go back to approval by the head of the registrar's office alone. Requests pending only the committee or the director go back to pending the head's decision, or count as approved if the head has already approved them. Committee marks stay as they are.
