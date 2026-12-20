# Spec Delta

## ADDED Requirements

### Requirement: Catalogue return reminder artwork fields
The system SHALL retrieve the barcode number, title, and date of creation from the collections catalogue for automatic return reminders.

#### Scenario: Catalogue provides reminder fields
- **WHEN** authorized staff or the reminder workflow requests the catalogue record for an artwork with an outstanding return
- **THEN** the system retrieves and retains the catalogue barcode number, title, and date of creation for the reminder

#### Scenario: Catalogue reminder fields are unavailable
- **WHEN** the collections catalogue cannot provide one or more required reminder fields
- **THEN** the system reports the missing fields and does not present the reminder as catalogue-backed

#### Scenario: Catalogue record changes after retrieval
- **WHEN** catalogue artwork fields change after a reminder record is created
- **THEN** the system preserves the retrieved reminder fields and indicates that the snapshot may be stale
