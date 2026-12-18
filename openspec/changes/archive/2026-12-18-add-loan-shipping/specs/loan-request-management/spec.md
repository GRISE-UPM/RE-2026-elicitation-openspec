## ADDED Requirements

### Requirement: Carrier selection
The museum SHALL choose the carrier for a loan from its approved list of fine-art carriers.

#### Scenario: Carrier on the approved list
- **WHEN** the registrar assigns a carrier that is on the approved list
- **THEN** the system accepts the assignment

#### Scenario: Carrier not on the approved list
- **WHEN** the registrar assigns a carrier that is not on the approved list
- **THEN** the system does not accept the assignment

### Requirement: Climate-controlled crates for high-value works
The system SHALL require custom crates with climate control for works worth more than 200000 euros.

#### Scenario: Work worth 250000 euros
- **WHEN** a loan includes a work worth 250000 euros
- **THEN** the shipment requires a custom crate with climate control

#### Scenario: Work worth 150000 euros
- **WHEN** a loan includes a work worth 150000 euros
- **THEN** a custom crate with climate control is not required