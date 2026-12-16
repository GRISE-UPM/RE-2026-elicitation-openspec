# Spec Delta

## Purpose

Keeps a complete, retrievable history of artwork loans and their supporting information so staff can review loan activity, prepare reports, and catch inconsistent insurance or date data.

## ADDED Requirements

### Requirement: Maintain loan history
The system SHALL maintain a history of every artwork loan, including its recorded lifecycle information.

#### Scenario: Staff review a loan history
- **WHEN** an authorised user opens a loan record
- **THEN** the system presents the recorded history associated with that loan

### Requirement: Attach and retrieve loan documents
The system SHALL allow relevant documents to be attached to a loan record and retrieved later, including loan agreements, condition reports, shipment details, and return information.

#### Scenario: Staff attach and retrieve a loan document
- **WHEN** an authorised user attaches one of the supported loan documents and later retrieves it
- **THEN** the system makes the document available from the associated loan record

### Requirement: Prepare reports from loan information
The system SHALL support preparing reports using recorded loan information.

#### Scenario: Staff prepare a loan report
- **WHEN** an authorised user prepares a report from loan information
- **THEN** the system provides the recorded information for inclusion in the report

### Requirement: Flag inconsistent loan dates
The system SHALL check loan dates for inconsistencies with recorded loan information and confirmed applicable loan duration rules.

#### Scenario: Loan dates conflict with confirmed duration rules
- **WHEN** a user records loan dates that conflict with the confirmed applicable loan duration rules
- **THEN** the system flags the date inconsistency for correction or review

#### Scenario: Loan dates are consistent with confirmed duration rules
- **WHEN** a user records loan dates that are consistent with the confirmed applicable loan duration rules
- **THEN** the system does not flag a duration inconsistency

### Requirement: Flag insurance coverage gaps
The system SHALL check recorded insurance dates against the artwork's departure and return dates and flag coverage that does not span the full period.

#### Scenario: Insurance dates do not cover the loan period
- **WHEN** recorded insurance coverage starts after departure or ends before the artwork returns to the gallery
- **THEN** the system flags an insurance coverage gap

#### Scenario: Insurance dates cover the loan period
- **WHEN** recorded insurance coverage spans from departure through return to the gallery
- **THEN** the system does not flag an insurance coverage gap
