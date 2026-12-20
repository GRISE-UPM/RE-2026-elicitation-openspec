# collections-catalogue-integration Specification

## Purpose

The collections-catalogue-integration capability lets authorized museum staff retrieve authoritative artwork records and loan availability from the collections catalogue and use that information when preparing outgoing loan requests.

## Requirements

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

### Requirement: Catalogue loan availability
The system SHALL allow authorized staff to check whether a catalogue artwork is available for a requested loan period.

#### Scenario: Catalogue reports available
- **WHEN** authorized staff request availability for a catalogue artwork and date period
- **THEN** the system displays that the artwork is available and records the queried period

#### Scenario: Catalogue reports unavailable
- **WHEN** the catalogue reports an existing commitment or loan conflict for the queried period
- **THEN** the system displays that the artwork is unavailable and identifies the reported conflict where provided

#### Scenario: Availability cannot be determined
- **WHEN** the catalogue cannot determine availability for the queried period
- **THEN** the system reports availability as unknown and does not present the artwork as available

### Requirement: Catalogue-to-loan draft
The system SHALL let authorized staff copy a retrieved catalogue artwork record into an outgoing loan draft without editing the catalogue source.

#### Scenario: Staff adds a catalogue artwork to a draft
- **WHEN** authorized staff select a retrieved catalogue artwork for an outgoing loan draft
- **THEN** the system stores the catalogue identifier and a snapshot of the retrieved artwork fields used in the draft

#### Scenario: Staff links an unavailable artwork
- **WHEN** authorized staff attempt to add an artwork reported unavailable for the loan period
- **THEN** the system warns that the artwork is unavailable and requires the staff member to confirm the loan workflow can proceed

### Requirement: Catalogue retrieval audit
The system SHALL retain retrieval status and timestamps for catalogue artwork and availability lookups associated with a loan draft or request.

#### Scenario: Staff reviews catalogue retrieval history
- **WHEN** authorized staff view a loan draft linked to a catalogue artwork
- **THEN** the system displays the catalogue identifier, retrieval time, source status, and availability query result

#### Scenario: Catalogue record changes after retrieval
- **WHEN** a retrieved catalogue snapshot differs from later catalogue data
- **THEN** the system preserves the retrieved snapshot and indicates that it may be stale without changing the catalogue source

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
