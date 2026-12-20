# loan-documentation Specification

## Purpose

Enables museum staff to attach documentation to artwork loans and retrieve documentation associated with each loan.
Each artwork must be associated with only one loan.

## Requirements

### Requirement: Attach documents to artwork loans

The system SHALL allow museum staff to attach documents to an artwork loan.

#### Scenario: Museum staff attaches a document

- **WHEN** museum staff attaches a document to an artwork loan
- **THEN** the system SHALL associate the document with that artwork loan

### Requirement: Retrieve artwork loan documentation

The system SHALL allow museum staff to retrieve the documentation associated with an artwork loan.

#### Scenario: Museum staff retrieves loan documentation

- **WHEN** museum staff selects an artwork loan
- **THEN** the system SHALL provide access to the documents associated with that loan
