# Tasks

## 1. Artwork Persistence

- [ ] 1.1 Create the artwork data model and persistence structure, including barcode, title, artist, acquisition date, and current location; verify required fields and unique-barcode constraints are enforced by focused tests.
- [ ] 1.2 Implement artwork creation and lookup workflows; verify successful creation, missing-field rejection, duplicate-barcode rejection, and lookup by barcode and search fields.

## 2. Location Movement

- [ ] 2.1 Implement movement event persistence and an atomic shipment operation that sets the destination as the current location; verify shipment tests cover success and missing-destination rejection.
- [ ] 2.2 Implement an atomic return operation that sets the receiving location as the current location; verify return tests cover successful location updates and required return fields.
- [ ] 2.3 Preserve each movement event and display the artwork's current location; verify concurrent or repeated movement tests keep history and current location consistent.

## 3. Loan History Experience

- [ ] 3.1 Implement chronological loan-history retrieval for an artwork; verify shipment and return events appear with their locations and effective dates.
- [ ] 3.2 Implement the empty-history result and artwork-not-found result; verify both cases return clear, test-covered responses.

## 4. Integration and Verification

- [ ] 4.1 Add end-to-end verification for create, ship, return, lookup, and history workflows; verify one artwork can be tracked through multiple movements without losing earlier events.
- [ ] 4.2 Document the user-visible create, lookup, shipment, return, and history workflows; verify the documentation matches the implemented behavior.
