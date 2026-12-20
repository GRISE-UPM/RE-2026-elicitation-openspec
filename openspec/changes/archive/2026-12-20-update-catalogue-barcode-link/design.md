# Design

## Context

The existing catalogue integration retrieves artwork records by stable catalogue identifier and is read-only. This change makes barcode labels the lookup link and adds controlled writes of loan details, dates, and current artwork location. See `proposal.md` for motivation and `specs/collections-catalogue-integration/spec.md` for behavior.

## Goals / Non-Goals

**Goals:**
- Resolve a barcode label to exactly one catalogue artwork.
- Link loan records to the resolved catalogue artwork.
- Write only permitted loan detail, date, and location fields back to the catalogue.
- Preserve catalogue artwork fields and write history.
- Reject unknown, ambiguous, or unauthorized barcode/link operations.

**Non-Goals:**
- Modify catalogue identity, title, description, or other artwork metadata.
- Define the catalogue API, schema, or field names.
- Replace existing availability checks or retrieval audit behavior.
- Infer a location from an incomplete or cancelled loan.

## Decisions

- Use barcode label as the primary lookup key. The lookup service asks the catalogue for an exact barcode match and requires exactly one result. It no longer uses a stable catalogue identifier as the primary loan-system link.
- Store a loan-to-catalogue link containing the barcode, catalogue artwork identifier, link timestamp, and link status. The catalogue identifier remains an internal resolved reference, while the barcode is the user-facing lookup key.
- Use a strict allowlist for catalogue writes: loan identity, borrower or lending institution, current artwork location, loan start date, agreed return date, and loan outcome. Reject any write outside that allowlist.
- Perform writes as a field-scoped update to the linked catalogue artwork, not a whole-record replacement. Preserve unrelated catalogue fields and record the attempted fields, result, timestamp, and actor.
- Resolve barcode ambiguity before creating a link. Unknown or multiple matches return a failure and do not create or change a loan-catalogue link.
- Update catalogue location and dates whenever a linked loan is created, updated, completed, or cancelled. A completion or cancellation writes the current artwork location and loan outcome, while preserving the historical loan record.
- Keep retrieval and write audit records separate: retrieval history records catalogue lookup outcomes; write history records permitted field changes and failures.

Alternatives considered:
- Continuing to use stable catalogue identifiers as the primary link was rejected because staff use barcode labels on physical artworks.
- Replacing the whole catalogue record was rejected because it can overwrite unrelated catalogue data.
- Storing location only in the loan system was rejected because staff need to see where each artwork is located from the catalogue.
- Automatically resolving ambiguous barcodes was rejected because a barcode must identify exactly one artwork.

## Risks / Trade-offs

- [A barcode can be duplicated or changed] -> Require exact unique resolution and keep the resolved catalogue identifier with the link.
- [A catalogue write can fail after a loan change] -> Persist the loan change and a pending catalogue-write record; retry with an idempotent field-scoped update.
- [Catalogue fields can change concurrently] -> Use the catalogue's update/version mechanism where available and reject stale writes rather than overwriting unrelated fields.
- [A location may be stale when a loan ends] -> Require a current-location and outcome update on completion/cancellation and retain write failure status for staff review.
- [Permissions may be too broad] -> Enforce catalogue-write permission and a server-side field allowlist, not a client-only check.
- [The catalogue API may not support field-scoped writes] -> The integration adapter must expose a permitted-field update operation; if unavailable, block the write and surface the integration failure.

## Migration Plan

- Add barcode and catalogue-link fields to loan records while preserving existing stable catalogue identifiers for existing links.
- Backfill existing loan-catalogue links with barcode values only when a unique catalogue match is found; leave ambiguous or missing matches explicit.
- Add permitted catalogue write fields and write-history records without changing catalogue identity or descriptive fields.
- Keep existing catalogue reads available during migration.
- Roll back by disabling catalogue writes while retaining existing links and audit history.
