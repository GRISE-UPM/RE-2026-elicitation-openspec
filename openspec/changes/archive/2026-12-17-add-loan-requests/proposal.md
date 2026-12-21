# Proposal

## Why

Other institutions ask to borrow artworks from the museum for their exhibitions. The registrar's office needs a system where it records these loan requests, accepts them only from the kinds of borrowers the museum lends to and only when they arrive in time, and has the head of the registrar's office approve or reject each one.

## What Changes

- The registrar's office records each request a borrower sends to borrow one or more of the museum's artworks for an exhibition. Borrowers do not use the system themselves.
- Each request states the exhibition opening date and the date the works must come back.
- Only museums, foundations and public institutions can borrow artworks. Requests from any other kind of borrower are not accepted.
- A request must arrive at least thirty days before the exhibition opens. Later requests are not accepted.
- The head of the registrar's office approves or rejects every loan request. No one else can decide on a loan.

## Capabilities

### New Capabilities

- `loan-requests`: Recording a request to borrow artworks: who may submit one, what it contains, and how far ahead of the exhibition it must arrive.
- `loan-decisions`: Approving or rejecting a loan request, and who is allowed to do it.

### Modified Capabilities

None. There are no existing specifications.

## Impact

- New system: there is no existing code, API or data to change.
- Users: registrar's office staff, who record the requests borrowers send, and the head of the registrar's office, who decides on them.
- Open questions: what happens to a request that arrives less than thirty days before the opening, and how this fits with a review that takes about sixty days. See `openspec/questions-interview-2.md`.
