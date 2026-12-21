# Design

## Context

Documents can only be added today, and no one can change them. Condition reports, damage reports and the conservator's checks are their own records in `loan-condition`. No code exists yet; these choices guide it.

## Goals / Non-Goals

**Goals:**

**Non-Goals:**
- Deleting documents.
- Planning or costing restorations.
- Blocking loans or display of damaged works (see open questions).

## Decisions

- **Kind is optional in the API, default "other".** Old clients that attach without a kind keep working, as backwards compatibility requires.
- **Condition reports listed, not copied.** The loan's page merges attached documents with the loan's condition report records. Alternative: store condition reports as documents. Rejected: it would change `loan-condition` and the departure check.

## Risks / Trade-offs

- [The head changes an insurance certificate's file but not its details] → The certificate's dates and beneficiary stay as recorded; the head must correct them too. Noted as an open question.
- [Two damages before one restoration] → One restoration clears both; the conservator's description says what was done.

## Migration Plan

- Rollback: see proposal.md, Rollback Plan.
