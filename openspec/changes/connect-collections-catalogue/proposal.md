# Proposal

## Why

Museum staff currently need a reliable way to use authoritative collections-catalogue artwork records when preparing outgoing loans. Direct connection to the catalogue will reduce manual transcription and let staff determine whether a catalogue artwork is available for an intended loan period.

## What Changes

- Connect the outgoing-loan workflow to the museum's existing collections catalogue.
- Retrieve catalogue artwork records by stable catalogue identifier or supported search criteria.
- Retrieve loan-availability for a requested artwork and exhibition period.
- Allow authorized staff to review catalogue availability and copy the authoritative artwork data into the outgoing loan draft.
- Preserve catalogue identifiers and retrieval status so loan records remain traceable to the catalogue.

## Capabilities

### New Capabilities
- `collections-catalogue-integration`: Retrieve artwork catalogue records and loan availability for use by the outgoing-loan workflow.

### Modified Capabilities

None.

## Impact

- Collections catalogue read integration
- Outgoing-loan artwork selection and draft creation
- Artwork catalogue identifiers and cached/read-only catalogue fields
- Availability lookup for loan dates
- Integration error handling and retry behavior

### Assumptions

- The catalogue remains the authoritative source for artwork record data.
- Availability means no conflicting loan or museum commitment in the requested period, as reported by the catalogue or an availability service.
- Catalogue integration is initially read-only; this change does not edit catalogue records or reserve an artwork.
- The exact catalogue protocol and authentication mechanism are implementation details that must be established against the museum's existing system.
