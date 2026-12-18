# Design

## Context

`loan-decisions` lets the head of the registrar's office approve or reject a request under review. This change adds two reviews that must be recorded first. See `proposal.md` for the motivation and `specs/loan-decisions/spec.md` for the required behaviour.

## Goals / Non-Goals

**Goals:**
- One curator's review and one fitness-to-travel result per work, kept with the request, visible to the head when deciding.

**Non-Goals:**
- Making the reviews binding: the head still decides.
- Changing who can edit the loan agreement or the condition report (`access-control`).

## Decisions

### D1. One curator's review is enough
Any of the curators can record the review. If several do, the head sees all of them.
*Alternative:* every curator must review, or the curator in charge of the work. To confirm.

### D2. The head cannot decide until both reviews exist
"Sees both results before deciding" is read as a precondition: the system refuses a decision while a review is missing.
*Alternative:* the system shows what exists and lets the head decide anyway. Not chosen because the head would then decide without one of the results.

### D3. The reviews inform the decision but do not force it
The head can approve a request the curator disagreed with or a work the conservator found unfit. The review stays recorded with the request.
*Alternative:* "not fit to travel" rejects the request automatically. To confirm.

### D4. Recording a review is not changing loan information
`access-control` lets curators and the conservator view loan information without changing it. A review is their own opinion added to the request; the request, its documents and its dates are unchanged. If the museum reads it otherwise, `access-control` needs a MODIFIED requirement.

### D5. The loan agreement and condition report exist before approval as drafts
Curators must see them before the decision, while `loan-documents` keeps an agreement "for each approved loan". This change reads it as a draft agreement and a condition report prepared by the registrar's office for the request under review.

## Risks / Trade-offs

- [D1, D3 and D5 may not match how the museum works] → Confirm in the next interview.
- [A request can wait indefinitely for a missing review] → Out of scope; the head sees which review is missing.
