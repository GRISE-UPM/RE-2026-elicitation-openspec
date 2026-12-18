# Design

## Context

See `proposal.md` for motivation and scope. Elena confirmed in Interview 2 that the museum must be credited in the exhibition and catalogue, and that explicit permission is required for photographing a lent work.

## Goals / Non-Goals

**Goals:**
- Attach structured credit-line and photography-permission metadata directly to each loan record with audit trail logging.
- Default photography permissions conservatively to denied/not permitted until explicitly recorded.

**Non-Goals:**
- Managing copyright licensing contracts or image asset repositories.

## Decisions

- **Structured credit confirmation fields:** Track both `exhibitionCreditConfirmed` and `catalogueCreditConfirmed` plus the required credit line text so neither venue signage nor printed catalogues can be overlooked.
- **Explicit grantor field on photography permission:** Record who granted photography permission (`grantor`, `grantedAt`, `scope`) because Elena's phrasing in Session 2 ("The borrower has to give us permission to take photographs of the work") makes keeping the granting party explicit important until further clarified.

## Risks / Trade-offs

- **Direction of photography permission** → Recording `grantor` and `scope` explicitly supports both museum-granted and borrower-granted photography scenarios without schema changes.
