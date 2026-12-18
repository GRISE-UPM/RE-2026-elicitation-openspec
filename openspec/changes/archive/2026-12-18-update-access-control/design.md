# Design

## Context

`access-control` lists who can sign in and who can change loan documents. See `proposal.md` and `specs/access-control/spec.md`.

## Goals / Non-Goals

**Goals:**
- A director role with read-only access.
- An explicit refusal for borrowers.
- Reviews by curators and the conservator allowed without weakening the rule on loan documents.

**Non-Goals:**
- What the director can do beyond viewing loans (approving, reports).
- Changing how registrar staff edit documents; see the conflict with `update-loan-documents`.

## Decisions

### D1. The director only views
"Can view loans" is read as read-only, like the curators. The director cannot change documents or record reviews.

### D2. A borrower is any person from a borrowing institution
Even when the borrower is itself a museum, its staff cannot sign in to this system.

### D3. "Review" covers the curator's review of the loan period and return date, and the conservator's fitness-to-travel and return checks
All of them are records of opinion added to the loan, not changes to its documents.

## Risks / Trade-offs

- [The "Registrar edits a document" scenario still contradicts `update-loan-documents`] → Resolve it when that change is archived, or in a follow-up change.
- [The Purpose of `access-control` does not mention the director] → Edit it in the main spec after archiving (see `tasks.md`).
