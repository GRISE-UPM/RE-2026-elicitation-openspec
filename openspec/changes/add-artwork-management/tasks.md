# Tasks

## 1. Artwork Records

- [ ] 1.1 Define the artwork data model, including barcode number, title, artist, acquisition date, and current location or movement status.
- [ ] 1.2 Implement artwork creation and lookup workflows.
- [ ] 1.3 Verify successful creation, required-field validation, and artwork lookup.

## 2. Artwork Location Tracking

- [ ] 2.1 Implement current artwork location and movement status retrieval.
- [ ] 2.2 Implement shipment recording with in-transit status and intended destination.
- [ ] 2.3 Implement arrival recording and confirmed destination updates.
- [ ] 2.4 Implement artwork return recording and receiving-location updates.
- [ ] 2.5 Verify successful location updates and missing-destination rejection.

## 3. Artwork Loan History

- [ ] 3.1 Implement the association between artworks and loan records.
- [ ] 3.2 Retain the borrowing institution and loan period for each recorded loan.
- [ ] 3.3 Preserve shipment, arrival, and return events without overwriting earlier events.
- [ ] 3.4 Implement chronological loan-history retrieval and empty-history handling.

## 4. Integration and Verification

- [ ] 4.1 Verify consistency between current location and movement history.
- [ ] 4.2 Verify that recording new movements preserves previous loan information.
- [ ] 4.3 Verify the complete artwork registration, shipment, arrival, return, and history workflows.
- [ ] 4.4 Document the supported workflows.
