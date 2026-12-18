# Design

## Context

See `proposal.md` for motivation and scope. Elena confirmed in Session 1 that regional heritage law requires formal authorisation before taking works out of the region and that borrowers' personal data is legally protected.

## Goals / Non-Goals

**Goals:**
- Treat out-of-region heritage authorisation as a hard dispatch gate evaluated deterministically from the borrowing museum's region.
- Segregate personal data fields (contact person name, direct email, phone) from institutional loan metadata so catalogue/history exports never leak protected personal data.

**Non-Goals:**
- Automated electronic filing with regional government heritage portals (manual recording of issued authorisation references and documents is sufficient until portal details are known).

## Decisions

- **Structured region attribute on borrowing institutions:** Classify every borrowing museum with a region field compared against the lending museum's configured home region. *Alternative considered:* Relying on a manual checkbox ("out of region?"), rejected because human selection errors could accidentally skip mandatory legal authorisation.
- **Separated PII projection for exports and catalogue sync:** Maintain distinct DTOs/views for internal registrar contact details versus institutional loan records so catalogue sync and external summaries never include personal data by construction.

## Risks / Trade-offs

- **Heritage authorisation validity windows or renewal on extensions** → Confirm in Session 2 whether an extension of an out-of-region loan requires a renewed heritage authorisation and what personal data retention period applies.
