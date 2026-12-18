# Design

## Context

The project is greenfield. This change builds on `add-loan-documents-and-history`, which keeps each loan's condition reports and its return date. See `proposal.md` for the motivation and the two specs under `specs/` for the required behaviour.

The statement is short, so several of its points can be read in more than one way. The decisions below record how this change reads them. Each one must be confirmed with the head of the registrar's office; if the answer differs, the specs change too.

## Goals / Non-Goals

**Goals:**
- One inspection per returned work, made by the conservator against the condition report before departure.
- Every damage of a lent work recorded once, whether the borrower reported it or the conservator found it, with its restorer and its insurer.

**Non-Goals:**
- Following the restoration itself (dates, cost, result) or the insurance claim.
- Penalties for a late or missing damage report. The system marks them; what follows is up to the museum.
- Choosing the technology, which is still pending from `add-loan-requests`.

## Decisions

### D1. The twenty-four hours run from when the borrower discovers the damage
"Within twenty-four hours" is read as: from the moment the borrower discovers the damage until the report reaches the museum. Exactly twenty-four hours is in time.
*Alternative:* from the moment the works arrive at the borrower, or from when they return. Not chosen because damage can happen at any moment of the loan.

### D2. A late damage report is marked, not rejected
Unlike late loan and extension requests, a damage report cannot be turned away: the damage exists either way. The system records it and marks it as late.

### D3. The conservator is a single role, distinct from registrar staff
The statement names "the conservator" as the person who inspects. Only that role records inspections.
*Alternative:* any registrar staff member can record them. Not chosen because the statement gives the task to the conservator.

### D4. One condition report before departure per work
The inspection compares with "the condition report made before it left". This reads the condition reports of `loan-documents` as being made per work, at least before departure.
*Alternative:* one condition report for the whole loan. Possible; the inspection would then show that report for every work.

### D5. The borrower chooses the restorer and the borrower's insurer pays
The statement is recorded as given. Because museums usually keep control over who restores their works, this point is worth checking first.
*Alternative:* the museum chooses the restorer. To confirm.

### D6. Staff record the borrower's reports and the restoration
The borrower does not use the system; its reports reach the museum and staff of the registrar's office enter them.

## Risks / Trade-offs

- [The readings in D1 to D6 may not match how the museum works; D5 in particular] → Confirm each one with the head of the registrar's office in the next interview and update the specs through a new change if needed.
- [The moment of discovery is given by the borrower and cannot be checked] → Accepted; the system records what the borrower states.
- [This change depends on a change that is not archived] → Archive `add-loan-documents-and-history` first.
