# Design

## Context

See `proposal.md` for motivation and scope. Session 2 resolved the approval ambiguity (every loan is approved by the head of the registrar's office) and added borrower eligibility, a €100/day late fee, and a loan overview list.

## Goals / Non-Goals

**Goals:**
- Enforce borrower institution taxonomy (`museum`, `foundation`, `public_institution`) at request intake.
- Compute late fees deterministically from the effective scheduled return date (including any approved extension).
- Provide a fast, scannable overview list tailored to Elena's daily workflow.

**Non-Goals:**
- Automated payment collection or external invoicing portals (late fees are recorded and synced to the museum accounting system).

## Decisions

- **Enumerated institution type on borrower entity:** Restrict borrower institution type to an explicit enum (`museum`, `foundation`, `public_institution`) rather than free text so eligibility checks cannot be bypassed by typos.
- **Effective return date calculation:** Compute overdue days against `extendedReturnDate ?? originalReturnDate` so committee-approved extensions do not trigger false late fees.
- **Dedicated overview query projection:** Join loan, borrower name, and artwork title into a lightweight read view ordered by upcoming return date by default.

## Risks / Trade-offs

- **Director permission overrides vs. head of registrar approval** → Standard approval requires the head of the registrar's office; any emergency override remains governed and audited under `access-control`.
