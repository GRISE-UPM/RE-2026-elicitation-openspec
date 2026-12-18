## ADDED Requirements

### Requirement: Condition check on return
The system SHALL require the conservator to compare each returned work with the condition report made before it left.

#### Scenario: Work returned
- **WHEN** a work comes back from a loan
- **THEN** the conservator compares its condition with the report made before it left

### Requirement: Damage reporting
The system SHALL require the borrower to report any damage to the museum within 24 hours.

#### Scenario: Damage reported in time
- **WHEN** the borrower reports damage 10 hours after it is found
- **THEN** the report meets the 24-hour rule

### Requirement: Damage restoration
The system SHALL record that damage is restored by whoever the borrower chooses and that the borrower's insurer pays for it.

#### Scenario: Damaged work
- **WHEN** a work is returned damaged
- **THEN** the restorer is chosen by the borrower and the cost is paid by the borrower's insurer

### Requirement: Lost works
The system SHALL record that, when a work is lost, the borrower hands the museum an equivalent work.

#### Scenario: Work lost
- **WHEN** a work is lost during a loan
- **THEN** the borrower must hand over an equivalent work

### Requirement: Late return fee
The system SHALL charge the borrower 100 euros for each day a work is returned after the agreed date.

#### Scenario: Work returned five days late
- **WHEN** a work is returned five days after the agreed date
- **THEN** the borrower is charged 500 euros
