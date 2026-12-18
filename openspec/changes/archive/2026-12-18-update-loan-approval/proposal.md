# Proposal

## Why

In interview 1 the specification recorded that the head of the registrar's office alone approves or refuses each loan request, and that a request is late when it arrives less than thirty days before the exhibition opening. Interview 2 corrected this. Loan requests are decided by the loans committee, which meets once a month, and the loan of a very valuable work also needs the director's approval. Because reviewing a request takes about sixty days, the museum wants requests at least ninety days before the opening.

## What Changes

- **BREAKING** The loans committee approves or refuses each pending loan request. The head of the registrar's office can no longer decide alone. The two requirements "Head of the registrar's office approves a request" and "Head of the registrar's office refuses a request" are replaced by "Loans committee approves a request" and "Loans committee refuses a request".
- **New rule**: a loan request that includes a work whose insured value is more than one hundred thousand euros is approved only when the director has also approved it. A request whose works are all insured for one hundred thousand euros or less needs only the committee's approval.
- **BREAKING** A request is flagged as late when it arrives less than ninety days before the exhibition opening, instead of thirty. The borrower is told that requests should arrive at least ninety days before the opening. A late request is still recorded as pending, as before.
- The example in "Borrowing institution submits a loan request" is updated so the valid request is not late under the new limit, and the request awaits the loans committee's decision.
- Unchanged: who may borrow, the six-month maximum, the return date being mandatory, and the three statuses "pending", "approved" and "refused".

## Capabilities

### New Capabilities
<!-- None. -->

### Modified Capabilities
- `loan-requests`: the decision moves from the head of the registrar's office to the loans committee (two requirements removed, two added); a new requirement for the director's approval of loans of works insured for more than one hundred thousand euros; the late-request limit goes from thirty to ninety days; the submission example is reworded.
- `loan-tracking`: the scenario "Borrower sees a refused request" in "Borrower follows the status of its loans" now says the loans committee refused the request. The rule itself does not change.

## Impact

- People involved: the loans committee now decides on requests; the director approves requests that include a work insured for more than one hundred thousand euros; the head of the registrar's office no longer decides alone; borrowers must send requests earlier.
- `loan-requests` reads the insured value that the curator in charge of the collection sets for each work of a pending request (`loan-insurance`, archived change `update-insurance-values`). The one-hundred-thousand-euro threshold is the same as the courier rule of `loan-transport`.
- `loan-tracking`: borrowers still see "pending", "approved" or "refused". A request waiting for the director's approval is shown as "pending".
- `loan-insurance`, `loan-transport`, `loan-extensions` and `condition-reports` are not changed. Who decides on extension requests was never stated and is not changed here (Open Question 7).
- Requests already pending under the old rule wait for the loans committee. Requests received less than ninety days before their opening become flagged as late.
- After archiving, the Purpose of `openspec/specs/loan-requests/spec.md` must be updated: it still says the head of the registrar's office approves or refuses each request.

## Assumptions

The client did not state these points. They are assumed for this proposal and kept out of the specs where possible.

- The decision of the loans committee is recorded in the system as one decision of the committee (for example by the person who keeps its minutes), not as votes of its members. No single member, including the head of the registrar's office or a curator, can decide alone.
- The committee "meets once a month" explains why reviews take about sixty days. The system does not schedule the meetings or assign requests to a meeting (Open Question 2).
- The director's approval and the committee's approval can be given in either order. The request stays "pending" until both are given.
- The director's approval depends on the insured values set by the curator at the moment the request is approved. A work without an insured value yet does not count as more than one hundred thousand euros (Open Question 4).
- When the committee refuses a request, the request is refused, whatever the value of its works; the director's approval is not needed.
- A late request is flagged for the loans committee, which takes the place of the head of the registrar's office in deciding whether the exhibition can be prepared in time.
- In interview 2 Elena alternated between her interview-1 statements ("every loan is approved by the head of the registrar's office", "at least thirty days before the opening") and new ones. Each time the contradiction was pointed out to her, she corrected herself explicitly: "the loans committee has to approve a loan before it goes ahead. They meet once a month", and "the request has to be here at least ninety days before the opening". She also stated three times, unprompted, that "works worth more than one hundred thousand euros also need the director's approval, as well as the committee's". The specs follow these corrections.
- "At least ninety days before the opening" includes the ninetieth day: a request that arrives exactly ninety days before the opening is not late.

## Open Questions

To confirm with Elena:

1. Who are the members of the loans committee? Is the head of the registrar's office one of them? Who records the committee's decision in the system?
2. Should the system help prepare the monthly meeting, for example by listing the requests to review at the next meeting, or recording the meeting date of each decision?
3. Can the director refuse a loan that the committee approved? If so, is the request then "refused"? Does the director decide before or after the committee?
4. Must the curator set the insured value of every work before the committee and the director decide? What happens if a value set after approval is more than one hundred thousand euros?
5. Is a late request (less than ninety days) still reviewed, or should the committee refuse it? Is there a minimum below which the museum does not accept the request at all?
6. Is the borrower told the reason when a request is refused, and told when a request waits for the director's approval?
7. Does the director's approval also apply to the extension of a loan that includes a work insured for more than one hundred thousand euros?
