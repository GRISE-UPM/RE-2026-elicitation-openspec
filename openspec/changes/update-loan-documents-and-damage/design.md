# Design

## Context

Documents can only be added today, and no one can change them. Condition reports, damage reports and the conservator's checks are their own records in `loan-condition`. No code exists yet; these choices guide it.

## Goals / Non-Goals

**Goals:**
- Add a kind and versions to documents without changing the attach and open API for existing clients.
- Derive "awaiting restoration" from records that already exist.

**Non-Goals:**
- Deleting documents.
- Planning or costing restorations.
- Blocking loans or display of damaged works (see open questions).

## Decisions

- **Versions as rows.** Each document has versions; the newest is shown. A change adds a row. Alternative: overwrite the file. Rejected: a signed agreement could be lost by mistake.
- **Kind is optional in the API, default "other".** Old clients that attach without a kind keep working, as backwards compatibility requires.
- **Condition reports listed, not copied.** The loan's page merges attached documents with the loan's condition report records. Alternative: store condition reports as documents. Rejected: it would change `loan-condition` and the departure check.
- **Changing a condition report is a new version of the condition report record.** The conservator's check compares with the latest version.
- **"Awaiting restoration" is worked out on read.** A work awaits restoration when its latest damage record is newer than its latest restoration record. No status column to keep in step.

## Risks / Trade-offs

- [The head changes an insurance certificate's file but not its details] → The certificate's dates and beneficiary stay as recorded; the head must correct them too. Noted as an open question.
- [Two damages before one restoration] → One restoration clears both; the conservator's description says what was done.

## Migration Plan

- Existing documents get kind "other" and one version each.
- Damage recorded before this change shows those works as awaiting restoration; the conservator clears the ones already restored.
- Rollback: see proposal.md, Rollback Plan.
