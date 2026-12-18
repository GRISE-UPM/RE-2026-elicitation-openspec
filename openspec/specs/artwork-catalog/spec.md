# artwork-catalog Specification

## Purpose

Manages core artwork records (title, artist, barcode number), synchronization with the museum collections catalogue, barcode scanner and printer integration, and post-return rest tracking.

## Requirements

### Requirement: Basic artwork record management
The system SHALL store and display a record for each artwork containing at least its title, artist, unique barcode number, and current availability status.

#### Scenario: Register a new artwork record
- **WHEN** a registrar staff member creates an artwork record with a title, artist, and unique barcode number
- **THEN** the system stores the artwork record and displays it with an initial available status

#### Scenario: Reject duplicate barcode number
- **WHEN** a user attempts to save an artwork record with a barcode number already assigned to another artwork
- **THEN** the system rejects the save and displays an error indicating the barcode is already in use

#### Scenario: Reject incomplete artwork metadata
- **WHEN** a user attempts to save an artwork record with a missing title, artist, or barcode number
- **THEN** the system rejects the save and identifies each missing mandatory field

### Requirement: Collections catalogue synchronization
The system SHALL synchronize artwork metadata and availability status with the museum's existing collections catalogue.

#### Scenario: Import artwork details from the collections catalogue
- **WHEN** an artwork record is imported or refreshed from the collections catalogue
- **THEN** the system populates or updates the artwork's title, artist, and barcode number without creating a duplicate record

#### Scenario: Propagate loan and rest status to the collections catalogue
- **WHEN** an artwork transitions to on-loan, resting, or available status
- **THEN** the system publishes the updated availability status to the collections catalogue

#### Scenario: Catalogue sync failure handling
- **WHEN** the collections catalogue is unreachable during synchronization
- **THEN** the system preserves existing local artwork records and notifies the user that synchronization failed

### Requirement: Barcode scanner and printer integration
The system SHALL support looking up artworks via the office barcode scanner and printing barcode labels via the office barcode printer.

#### Scenario: Look up artwork by scanning barcode
- **WHEN** a user scans an artwork's barcode label with the barcode scanner
- **THEN** the system opens the matching artwork record

#### Scenario: Scan an unrecognized barcode
- **WHEN** a user scans a barcode number that does not match any stored artwork record
- **THEN** the system informs the user that no matching artwork was found without altering existing records

#### Scenario: Print barcode label for an artwork
- **WHEN** a user requests a barcode label for an artwork record
- **THEN** the system sends the artwork's barcode label to the configured office barcode printer

### Requirement: Post-return 48-hour rest period
The system SHALL enforce a 48-hour rest period after an artwork returns from a loan before it can be marked as returned to public display.

#### Scenario: Artwork enters rest period upon return
- **WHEN** an artwork is recorded as returned from a loan
- **THEN** the system sets the artwork status to resting for 48 hours from the return timestamp

#### Scenario: Block return to display before 48 hours elapse
- **GIVEN** an artwork is in resting status with fewer than 48 hours elapsed since its return timestamp
- **WHEN** a user attempts to mark the artwork as on display
- **THEN** the system rejects the status change and displays the remaining rest duration

#### Scenario: Artwork completes 48-hour rest period
- **WHEN** 48 hours have elapsed since the artwork's return timestamp
- **THEN** the system allows the artwork to be marked as available for display
