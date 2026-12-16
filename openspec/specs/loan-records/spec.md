# loan-records Specification

## Purpose

Keeps a complete, retrievable history of artwork loans and their supporting information so staff can review loan activity, prepare reports, and review related date and insurance information.

## Requirements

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

### Requirement: Present loan dates for review
The system SHALL make recorded loan dates and related extension information available together for review.

#### Scenario: Staff review loan dates
- **WHEN** an authorised user reviews dates for a loan
- **THEN** the system presents the recorded loan dates and related extension information together

### Requirement: Present insurance dates for review
The system SHALL make recorded insurance coverage dates and the artwork's departure and return dates available together for review.

#### Scenario: Staff review insurance dates
- **WHEN** an authorised user reviews insurance coverage for an artwork on loan
- **THEN** the system presents the coverage dates with the departure and return dates for comparison
