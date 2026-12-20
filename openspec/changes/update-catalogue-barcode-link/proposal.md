# Proposal

## Why

The loan system currently identifies catalogue artwork through a stable catalogue identifier, but barcode labels are the physical link used by staff. The catalogue also remains read-only, so loan details and dates cannot be written back to show where each artwork is located.

## What Changes

- **BREAKING**: Use artwork barcode labels instead of stable catalogue identifiers as the lookup link between the loan system and the collections catalogue.
- Allow authorized staff to link loan details and loan dates back to the catalogue record.
- Let the catalogue retain loan location data so staff can track where each artwork is located.
- Replace the existing read-only catalogue connection with controlled catalogue writes for loan location and date information.
- Preserve catalogue retrieval history and avoid overwriting unrelated catalogue fields.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `collections-catalogue-integration`: Change artwork lookup to use barcode labels and allow controlled writes of loan details, dates, and location.

## Impact

- Barcode-based catalogue lookup and matching
- Catalogue write permissions and authorization
- Loan detail, date, and location synchronization
- Catalogue retrieval and write history
- Conflict handling when a barcode is unknown or already linked

### Assumptions

- A barcode label is unique and identifies one catalogue artwork.
- Loan details and dates are written only for authorized staff and only to the linked catalogue artwork.
- The catalogue remains authoritative for artwork identity and descriptive fields; the loan system updates only loan-location and date fields.
- The exact catalogue field names and write API are implementation details to be resolved in design and tasks.
