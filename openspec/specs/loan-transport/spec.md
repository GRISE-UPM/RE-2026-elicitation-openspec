# loan-transport Specification

## Purpose

Records how the works of an approved loan travel: the carrier chosen from the museum's list of approved fine-art carriers, the crate of each work, custom-made with climate control for works insured for more than twenty thousand euros, and the courier of the registrar's office who accompanies works insured for more than one hundred thousand euros.

## Requirements

### Requirement: Registrar's office keeps the list of approved fine-art carriers
The system SHALL keep a list of approved fine-art carriers. The system SHALL allow the registrar's office to add a carrier to the list and to remove a carrier from it.

#### Scenario: Carrier is added to the list
- **GIVEN** a list of approved fine-art carriers that does not include Artmove Transports
- **WHEN** the registrar's office adds Artmove Transports to the list
- **THEN** Artmove Transports appears among the approved fine-art carriers

#### Scenario: Carrier is removed from the list
- **GIVEN** a list of approved fine-art carriers that includes Artmove Transports
- **WHEN** the registrar's office removes Artmove Transports from the list
- **THEN** Artmove Transports no longer appears among the approved fine-art carriers

### Requirement: Registrar's office chooses the carrier of a loan from the approved list
The system SHALL allow the registrar's office to choose one carrier for a loan whose request has the status "approved". The carrier SHALL be on the list of approved fine-art carriers. The system SHALL NOT record a carrier that is not on the list, and SHALL NOT record a carrier for a loan request that is pending or refused.

#### Scenario: Approved carrier is chosen for an approved loan
- **GIVEN** an approved loan
- **AND** Artmove Transports is on the list of approved fine-art carriers
- **WHEN** the registrar's office chooses Artmove Transports as the carrier of the loan
- **THEN** the carrier of the loan is Artmove Transports

#### Scenario: Carrier not on the approved list
- **GIVEN** an approved loan
- **AND** QuickParcel is not on the list of approved fine-art carriers
- **WHEN** the registrar's office tries to choose QuickParcel as the carrier of the loan
- **THEN** the carrier is not recorded
- **AND** the registrar's office is told that the carrier must be chosen from the list of approved fine-art carriers

#### Scenario: Carrier for a loan request that is still pending
- **GIVEN** a loan request with the status "pending"
- **WHEN** the registrar's office tries to choose a carrier for it
- **THEN** the carrier is not recorded
- **AND** the registrar's office is told that a carrier is chosen only for an approved loan

### Requirement: Each work travels in its own crate
The system SHALL allow the registrar's office to record the crate in which each work of an approved loan travels. A crate SHALL hold one work only. The system SHALL NOT record a work in a crate that is already recorded for another work.

#### Scenario: Crate is recorded for a work
- **GIVEN** an approved loan that includes the work with inventory number 2024.017
- **WHEN** the registrar's office records that work 2024.017 travels in crate C-12
- **THEN** the crate of work 2024.017 for that loan is C-12

#### Scenario: Second work in the same crate
- **GIVEN** an approved loan that includes the works 2024.017 and 2024.018
- **AND** work 2024.017 is recorded in crate C-12
- **WHEN** the registrar's office tries to record work 2024.018 in crate C-12
- **THEN** the crate of work 2024.018 is not recorded
- **AND** the registrar's office is told that each work travels in its own crate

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

### Requirement: Works insured for more than twenty thousand euros travel in a custom crate with climate control
When the registrar's office records the crate of a work of an approved loan, the system SHALL record whether the crate is custom-made for that work and whether it has climate control. For a work whose insured value is more than twenty thousand euros, the system SHALL NOT record a crate that is not custom-made or has no climate control. The system SHALL NOT record such a work as having left the museum until a custom crate with climate control is recorded for it.

#### Scenario: Custom climate-controlled crate is recorded for a work above twenty thousand euros
- **GIVEN** an approved loan that includes the work with inventory number 2024.017, with an insured value of 45,000 euros
- **WHEN** the registrar's office records that work 2024.017 travels in crate C-12, custom-made for the work and with climate control
- **THEN** the crate of work 2024.017 for that loan is C-12, custom-made with climate control

#### Scenario: Standard crate for a work above twenty thousand euros
- **GIVEN** an approved loan that includes the work with inventory number 2024.017, with an insured value of 45,000 euros
- **WHEN** the registrar's office tries to record that work 2024.017 travels in crate C-12, a standard crate without climate control
- **THEN** the crate of work 2024.017 is not recorded
- **AND** the registrar's office is told that a work insured for more than twenty thousand euros travels in a custom crate with climate control

#### Scenario: Custom crate without climate control for a work above twenty thousand euros
- **GIVEN** an approved loan that includes the work with inventory number 2024.017, with an insured value of 45,000 euros
- **WHEN** the registrar's office tries to record that work 2024.017 travels in crate C-12, custom-made for the work but without climate control
- **THEN** the crate of work 2024.017 is not recorded
- **AND** the registrar's office is told that a work insured for more than twenty thousand euros travels in a custom crate with climate control

#### Scenario: Work above twenty thousand euros without a custom climate-controlled crate cannot leave
- **GIVEN** a work of an approved loan with an insured value of 45,000 euros and a departure condition report on file
- **AND** no custom crate with climate control is recorded for it
- **WHEN** the registrar's office tries to record that the work has left the museum
- **THEN** the departure is not recorded
- **AND** the registrar's office is told that a work insured for more than twenty thousand euros travels in a custom crate with climate control

#### Scenario: Work above twenty thousand euros leaves in its custom climate-controlled crate
- **GIVEN** a work of an approved loan with an insured value of 45,000 euros and a departure condition report on file
- **AND** crate C-12, custom-made for the work and with climate control, is recorded for it
- **WHEN** the registrar's office records that the work has left the museum on 1 March
- **THEN** the work is recorded as having left the museum on 1 March

#### Scenario: Work insured at exactly twenty thousand euros
- **GIVEN** an approved loan that includes the work with inventory number 2024.018, with an insured value of 20,000 euros and a departure condition report on file
- **WHEN** the registrar's office records that work 2024.018 travels in crate C-13, a standard crate without climate control
- **AND** the registrar's office records that the work has left the museum on 1 March
- **THEN** the crate of work 2024.018 for that loan is C-13
- **AND** the work is recorded as having left the museum on 1 March
