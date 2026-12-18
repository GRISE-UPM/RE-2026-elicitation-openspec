# Design

## Context

`loan-documents` keeps the documents of each loan, recorded by hand, and `loan-return-inspection` compares a returned work with its condition report before departure. See `proposal.md` and the two delta specs under `specs/`.

## Goals / Non-Goals

**Goals:**
- The agreement generated from the request, with no typing.
- Documents that never lose their original content.
- One clearly identified reference report per work for the return check.

**Non-Goals:**
- The wording and layout of the generated agreement.
- Correction notes on requests, decisions or history entries; only loan documents are covered.

## Decisions

### D1. The loan terms come from the museum's standard terms
The request holds the work, the borrower, the dates and the contact information. "The loan terms" of the agreement are read as the museum's standard terms, the same for every loan.
*Alternative:* terms specific to each loan, entered by staff. To confirm.

### D2. Correction notes apply to every loan document
Agreement, condition reports and insurance certificate. A note has its author (always the head of the registrar's office) and date, and is shown with the document.

### D3. Nobody overwrites or deletes a document, not even registrar staff
"Without deleting anything" is read as: once stored, a document's content is final for every user. This conflicts with the `access-control` scenario "Registrar edits a document", which should be modified in a later change to say that registrar staff add documents but do not change them.

### D4. The agreement exists only after approval
This conflicts with the pending change `add-loan-reviews`, where curators see the agreement before the head decides. Options: curators review the data of the request instead of the agreement, or the agreement is generated when the request is accepted for review. To decide with the head of the registrar's office before archiving `add-loan-reviews`.

## Risks / Trade-offs

- [D3 and D4 leave conflicts with `access-control` and `add-loan-reviews`] → Resolve them before archiving, in this change or a follow-up one.
- [Every correction depends on the head of the registrar's office] → Follows the statement; revisit if it becomes a bottleneck.
