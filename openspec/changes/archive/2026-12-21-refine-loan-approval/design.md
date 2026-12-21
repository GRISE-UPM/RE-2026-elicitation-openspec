# Design

## Context

This refinement changes existing loan-request, agreement-preparation, and lifecycle specifications. It adds stricter request timing and approval evidence while preserving the head of the registrar's office as final approver.

## Goals / Non-Goals

**Goals:**

- Record the 30-day exhibition-opening notice requirement.
- Enforce the six-month maximum period and preserve extension ambiguity.
- Record curator approval and condition responsibility.
- Require director approval for artwork above EUR 100,000.
- Require both museum and borrower signatures on loan agreements.

**Non-Goals:**

- Choose whether extensions count toward the six-month maximum.
- Choose the exact stage for director approval of high-value artwork.
- Change the head of the registrar's office's final-approval authority.
- Add approval roles or permissions beyond existing responsibilities.

## Decisions

### Store separate approval records

Committee, curator, director, and registrar-approval outcomes will remain distinguishable. The final approver field remains the head of the registrar's office.

Alternatives considered:

- One approval boolean: rejected because it loses required approval evidence and role boundaries.
- Derive approval from request notes: rejected because approval stages need explicit records.

### Document unresolved policy questions

The confirmed six-month limit applies to the initial loan period. Whether extensions are included in this limit remains unresolved.

Director and committee approvals for high-value artworks will be recorded separately. Their exact positions in the approval workflow remain subject to stakeholder clarification.

Request notice periods will be evaluated using the actual receipt date rather than the date of registration in the system.

### Require dual agreement signatures

The agreement record will store a museum signature by the head of the registrar's office and a borrower signature on behalf of the borrowing institution.

Alternatives considered:

- Store a generic signed boolean: rejected because it does not identify both required signatories.
- Add external borrower accounts: rejected because external user accounts are outside scope.

## Risks / Trade-offs

- **Exhibition opening date is missing** → Do not apply a 30-day comparison until the date is recorded.
- **Artwork value is missing or ambiguous** → Keep director approval unresolved rather than assume the high-value threshold is met.
- **Curator approval responsibilities overlap committee approval** → Preserve separate records without merging their authorities.
- **Six-month period and extensions conflict** → Record both period and extension and defer policy resolution.

## Open Questions

- Does the six-month maximum include approved extensions?
- At what stage should director approval occur for artwork above EUR 100,000, relative to committee and head-of-registrar approval?
- What should happen when a loan request is received fewer than 30 days before the exhibition opening?
- Is curator approval mandatory for every loan?
- Does the high-value director approval rule apply to initial loans, extensions, or both?
- How should loan agreement signatures be recorded and verified?
