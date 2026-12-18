# Proposal

## Why

Retrieve artwork information and barcode label information from the existing collections catalogue.

## What Changes

The system must integrate with the museum's existing collections catalogue to retrieve information about artworks and their barcode labels.

## Capabilities

### New Capabilities

- `catalogue-integration`: Retrieve artwork information and barcode label information from the existing collections catalogue.

### Modified Capabilities

None.

## Impact

This greenfield change specifies business behavior for the museum loan system.

## Open Questions

- Which artwork and barcode label information is available and needed, and how are artworks identified?
- Is catalogue write access required? Are barcode generation or scanning needed?
- Are synchronization schedules needed, and what interface or technology does the catalogue support?
- Are integrations with accounting, email, or the calendar required?

The catalogue is an external system; no write access, scanning, generation, synchronization schedule, or technology is established.
