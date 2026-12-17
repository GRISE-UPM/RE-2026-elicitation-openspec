# loan-returns Specification

## Purpose

Records when a loaned work comes back and keeps it off display until it has rested for forty-eight hours.

## Requirements

### Requirement: Record a return
The system SHALL let museum staff record the date and time a loaned work comes back.

#### Scenario: Work comes back
- **GIVEN** a work out on loan
- **WHEN** staff record that it came back on 3 June at 09:00
- **THEN** the system records the work as returned on 3 June at 09:00

### Requirement: Forty-eight hours' rest
The system SHALL NOT let a returned work go on display until forty-eight hours after its return. It SHALL refuse an earlier attempt and say when the work can go on display.

#### Scenario: Display after forty-eight hours
- **GIVEN** a work returned on 3 June at 09:00
- **WHEN** staff put it on display on 5 June at 09:00
- **THEN** the system records the work as on display

#### Scenario: Display too early
- **GIVEN** a work returned on 3 June at 09:00
- **WHEN** staff try to put it on display on 5 June at 08:00
- **THEN** the system refuses
- **AND** says the work can go on display from 5 June at 09:00
