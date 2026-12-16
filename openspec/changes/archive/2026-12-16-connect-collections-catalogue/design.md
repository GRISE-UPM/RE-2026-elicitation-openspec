# Design

## Context

The outgoing-loan workflow needs read-only catalogue access while the catalogue remains the authoritative source. See `proposal.md` for scope and assumptions. The existing implementation is unspecified, so this design establishes integration boundaries before choosing a protocol or data adapter.

## Goals / Non-Goals

**Goals:**
- Retrieve stable catalogue artwork records for loan-draft selection.
- Query loan availability for an artwork and date period.
- Preserve catalogue identifier, retrieval status, and source snapshots.
- Handle catalogue outages and stale data clearly.
- Keep catalogue operations read-only.

**Non-Goals:**
- Editing catalogue object records.
- Reserving artworks or mutating catalogue availability.
- Choosing the exact catalogue vendor protocol before discovery.
- Displaying or syncing every possible collections-catalogue field.

## Decisions

- Introduce a catalogue integration boundary that owns record lookup, search, and availability queries. The loan workflow depends on this boundary rather than catalogue vendor details.
- Use the catalogue identifier as the stable link. Store a snapshot of retrieved loan-use fields in the loan draft, and separately retain retrieval status and time.
- Represent availability as `available`, `unavailable`, or `unknown`. Unknown must not be converted to available.
- Keep catalogue reads separate from loan mutations. Selecting an artwork adds data to a loan draft but does not reserve or approve catalogue availability.
- Define a timeout and retry policy for catalogue failures, but do not retry availability or lookup mutations because this integration is read-only.
- Add retrieval metadata to loan records: source identifier, retrieved time, catalogue status, and whether the snapshot may be stale.
- If a lookup fails, preserve the draft and show a recoverable integration error. Staff may retain manually entered draft fields only if the existing loan workflow permits it, but the catalogue identifier remains unverified.

Alternatives considered:
- A long-term local catalogue cache was rejected as the primary source because catalogue authority and availability may change.
- Automatically blocking all unavailable selections was not specified; the design will warn and require explicit staff confirmation instead.
- Writing catalogue fields on loan approval was rejected because it would create stale copies and lose snapshot provenance.

## Risks / Trade-offs

- [Catalogue APIs differ in search and availability semantics] -> Use an adapter boundary and normalize only the fields and states required by the loan workflow.
- [Catalogue downtime blocks artwork lookup] -> Provide retry, clear failure status, and preserve unsaved draft context.
- [Stale snapshots disagree with current catalogue data] -> Display retrieval time and mark snapshots stale when refreshed data differs or cannot be verified.
- [Availability may be approximate or source-specific] -> Record the source result as one of three states and display unknown rather than guessing.
- [Large catalogue records introduce unnecessary coupling] -> Retrieve and snapshot only loan-use fields, preserving a stable catalogue identifier for full lookup.

## Migration Plan

There is no existing catalogue integration to migrate. Deploy the adapter and integration read tests first, then enable staff lookup behind configuration. Existing loan drafts remain usable without catalogue IDs; catalogue linkage becomes optional until staff select a catalogue artwork.

## Open Questions

- What authentication and protocol does the existing museum catalogue expose.
- Which artwork fields are required in an outgoing loan draft.
- Whether availability is provided directly by the catalogue or by a separate loan/booking service.
