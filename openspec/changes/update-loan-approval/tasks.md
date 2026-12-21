# Tasks

## 1. Committee make-up

- [ ] 1.1 Refuse committee marks that break the make-up (director, one registrar's office member, one curator); test that a second curator and a conservator are refused with a reason

## 2. Approvals

- [ ] 2.1 Store head, committee and director decisions on each request; migrate existing decisions as head decisions; test that old approved and rejected requests keep their state
- [ ] 2.2 Let the head approve or reject; test that head approval alone leaves the request pending and head rejection rejects it
- [ ] 2.3 Let a committee member record the committee's decision; test approval and rejection, and that a non-member is refused
- [ ] 2.4 Need the director when any work's catalogue value is over €100,000; test that €150,000 waits for the director and exactly €100,000 does not
- [ ] 2.5 Refuse the director's decision on loans that do not need it; test the refusal and its reason
- [ ] 2.6 Approve a request once all needed approvals are in, in any order; test each order, and that no decision is accepted after a rejection
- [ ] 2.7 Keep the decide endpoint working without the new `as` field; test that an old call still records the head's decision

## 3. Loan state

- [ ] 3.1 Show a loan as approved only when all approvals are in; test that a loan approved by the head only shows as pending a decision
