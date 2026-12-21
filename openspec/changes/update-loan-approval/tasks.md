# Tasks

## 1. Committee

- [ ] 1.1 Mark the director, one registrar's office member and one curator as the committee; test that the curator is treated as curator and committee member

## 2. Approvals

- [ ] 2.1 Store head, committee and director decisions on each request; migrate existing decisions as head decisions; test that old approved and rejected requests keep their state
- [ ] 2.2 Let the head approve or reject; test that head approval alone leaves the request pending and head rejection rejects it
- [ ] 2.3 Let a committee member record the committee's decision; test approval and rejection, and that a non-member is refused
- [ ] 2.4 Need the director when any work is worth more than €100,000; test that €150,000 waits for the director and exactly €100,000 does not
- [ ] 2.5 Approve a request once all needed approvals are in; test that the last approval approves it and a rejection rejects it

## 3. Loan state

- [ ] 3.1 Show a loan as approved only when all approvals are in; test that a loan approved by the head only shows as pending a decision
