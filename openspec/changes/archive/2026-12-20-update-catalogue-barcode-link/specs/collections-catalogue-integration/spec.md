# Spec Delta

## MODIFIED Requirements

### Requirement: Catalogue artwork lookup
The system SHALL allow authorized staff to retrieve an artwork catalogue record by artwork barcode label or supported search criteria.

#### Scenario: Lookup by barcode
- **WHEN** authorized staff provide a valid artwork barcode label
- **THEN** the system retrieves the matching artwork record and displays its catalogue title, barcode, identifier, and available descriptive fields

#### Scenario: Lookup by stable identifier
- **WHEN** authorized staff provide a stable catalogue identifier instead of a barcode
- **THEN** the system rejects the identifier lookup and requires an artwork barcode label

#### Scenario: Lookup cannot find artwork
- **WHEN** authorized staff search with criteria that match no catalogue artwork
- **THEN** the system reports that no matching catalogue record was found

#### Scenario: Catalogue lookup is unavailable
- **WHEN** the collections catalogue cannot be reached for an artwork lookup
- **THEN** the system reports the integration failure and does not present the lookup as successful

### Requirement: Read-only catalogue connection
The system SHALL allow authorized staff to write only loan details, loan dates, and artwork location information to the linked catalogue record, and SHALL reject all unrelated catalogue mutations.

#### Scenario: Staff uses a controlled catalogue write
- **WHEN** authorized staff link loan details, loan dates, and location to a catalogue artwork
- **THEN** the system writes only those permitted fields and preserves all unrelated catalogue fields

#### Scenario: Staff uses a read-only integration action
- **WHEN** authorized staff perform an allowed catalogue lookup
- **THEN** the system retrieves the requested information without modifying the collections catalogue

#### Scenario: Integration attempts a catalogue mutation
- **WHEN** an implementation or action attempts to modify catalogue fields other than loan details, loan dates, or artwork location
- **THEN** the system rejects the mutation and leaves the collections catalogue unchanged

#### Scenario: Unauthorized user attempts a catalogue write
- **WHEN** a user without catalogue write permission attempts to link loan details or dates
- **THEN** the system rejects the write and leaves the linked catalogue record unchanged

## ADDED Requirements

### Requirement: Barcode-linked catalogue loan records
The system SHALL link a loan record to the catalogue artwork identified by the artwork's barcode label.

#### Scenario: Barcode links a loan to catalogue artwork
- **WHEN** authorized staff provide a barcode that identifies one catalogue artwork for a loan
- **THEN** the system associates the loan with that catalogue artwork and retains the barcode link

#### Scenario: Barcode does not identify an artwork
- **WHEN** authorized staff provide a barcode that has no matching catalogue artwork
- **THEN** the system rejects the link and reports that the barcode is unknown

#### Scenario: Barcode identifies multiple artworks
- **WHEN** a barcode matches more than one catalogue artwork
- **THEN** the system rejects the link and requires staff to resolve the ambiguous barcode

### Requirement: Catalogue loan location and dates
The system SHALL write loan details and loan dates to the linked catalogue artwork so staff can track where the artwork is located.

#### Scenario: Loan details are linked to catalogue
- **WHEN** authorized staff link a loan to a catalogue artwork by barcode
- **THEN** the system writes the loan identity, borrower or lending institution, artwork location, and loan dates to the catalogue record

#### Scenario: Loan dates change
- **WHEN** authorized staff update a linked loan's start date or return date
- **THEN** the system updates the corresponding catalogue loan dates and preserves the existing catalogue artwork fields

#### Scenario: Loan ends
- **WHEN** a linked loan is completed or cancelled
- **THEN** the system updates the catalogue location and date information to reflect the current artwork location and loan outcome
