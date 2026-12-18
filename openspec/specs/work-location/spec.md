# work-location Specification

## Purpose

Lets the museum know at any moment where each work of its collection is: in the museum, or out on loan and with which institution.

## Requirements

### Requirement: The museum can see where each work is
The system SHALL show, for any work of the collection, whether it is in the museum or out on loan, and, when it is out on loan, the institution that borrowed it and the loan it belongs to.

#### Scenario: Work that has never been lent
- **WHEN** someone at the museum consults where a work that has never been lent is
- **THEN** the system shows that the work is in the museum

#### Scenario: Work out on loan
- **WHEN** someone at the museum consults where a work is, and the work belongs to a loan that has a shipment date and no return date
- **THEN** the system shows that the work is out on loan, the institution that borrowed it, and the loan

#### Scenario: Work back from a loan
- **WHEN** someone at the museum consults where a work is, and every loan the work belonged to has a return date
- **THEN** the system shows that the work is in the museum

### Requirement: The location follows the loan history
The system SHALL derive where a work is from the shipment and return dates of its loans, so that recording a shipment or a return changes the location shown without any other action.

#### Scenario: Recording a shipment moves the work out
- **WHEN** a member of the registrar's office staff records the shipment date of a loan
- **THEN** every work of that loan is shown as out on loan to the borrowing institution

#### Scenario: Recording a return brings the work back
- **WHEN** a member of the registrar's office staff records the return date of a loan
- **THEN** every work of that loan is shown as in the museum

### Requirement: A work cannot be out on two loans at once
The system SHALL refuse to record the shipment of a loan if any of its works is already out on another loan.

#### Scenario: Shipping a work that is already out
- **WHEN** a member of the registrar's office staff records the shipment of a loan that includes a work already out on another loan
- **THEN** the system does not record the shipment and says which work is already out and on which loan
