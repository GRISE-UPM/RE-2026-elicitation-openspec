## MODIFIED Requirements

### Requirement: Works worth more than one hundred thousand euros travel with a courier
The system SHALL require a courier for each work of an approved loan whose insured value is more than one hundred thousand euros. The courier SHALL be a member of the registrar's office. The system SHALL NOT record as courier a person who is not a member of the registrar's office. The system SHALL NOT record such a work as having left the museum until a courier is named for it.

#### Scenario: Courier is named for a work above one hundred thousand euros
- **GIVEN** a work of an approved loan with an insured value of 250,000 euros
- **AND** Marta is a member of the registrar's office
- **WHEN** the registrar's office names Marta as the courier of that work
- **THEN** the courier of the work for that loan is Marta

#### Scenario: Work above one hundred thousand euros without a courier cannot leave
- **GIVEN** a work of an approved loan with an insured value of 250,000 euros and a departure condition report on file
- **AND** no courier is named for it
- **WHEN** the registrar's office tries to record that the work has left the museum
- **THEN** the departure is not recorded
- **AND** the registrar's office is told that a work worth more than one hundred thousand euros travels with a courier from the registrar's office

#### Scenario: Work above one hundred thousand euros leaves with its courier
- **GIVEN** a work of an approved loan with an insured value of 250,000 euros and a departure condition report on file
- **AND** Marta of the registrar's office is named as its courier
- **WHEN** the registrar's office records that the work has left the museum on 1 March
- **THEN** the work is recorded as having left the museum on 1 March

#### Scenario: Work declared at exactly one hundred thousand euros
- **GIVEN** a work of an approved loan with an insured value of 100,000 euros and a departure condition report on file
- **AND** no courier is named for it
- **WHEN** the registrar's office records that the work has left the museum on 1 March
- **THEN** the work is recorded as having left the museum on 1 March

#### Scenario: Courier who is not from the registrar's office
- **GIVEN** a work of an approved loan with an insured value of 250,000 euros
- **AND** Paul is a curator and not a member of the registrar's office
- **WHEN** the registrar's office tries to name Paul as the courier of that work
- **THEN** the courier is not recorded
- **AND** the registrar's office is told that the courier must be a member of the registrar's office
