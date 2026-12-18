## ADDED Requirements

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
