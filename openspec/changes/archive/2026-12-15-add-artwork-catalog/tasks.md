# Tasks

## 1. Artwork Domain Model & Storage

- [ ] 1.1 Implement artwork record creation, lookup, and uniqueness validation for title, artist, barcode number, and availability status; verify unit tests cover valid creation and duplicate barcode rejection.
- [ ] 1.2 Implement 48-hour post-return rest period state transitions and display-eligibility checks; verify unit tests cover return timestamp entry, blocked early display, and eligibility after 48 hours.

## 2. Collections Catalogue Integration

- [ ] 2.1 Implement the collections catalogue synchronization adapter to import/update artwork metadata without duplicating records; verify integration tests cover sync updates and catalogue-unreachable failure preservation.

## 3. Barcode Hardware Integration

- [ ] 3.1 Implement barcode scanner lookup flow and unknown-barcode error feedback; verify UI/integration tests confirm scanning opens the matching artwork record.
- [ ] 3.2 Implement barcode label print output for the office barcode printer; verify automated tests confirm label generation and print dispatch.

## Workflow follow-up

- Validate the change strictly with `openspec validate add-artwork-catalog --strict`.
- Archive the change once proposal and specification review is complete.
