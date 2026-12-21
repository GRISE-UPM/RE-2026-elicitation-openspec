# Spec Delta

## Purpose

Records how and when each loan travels: an approved fine-art carrier, a courier and a climate-controlled crate when a work's value calls for them, and the shipment and return dates.

## ADDED Requirements

### Requirement: List of approved carriers
The system SHALL keep the museum's list of approved fine-art carriers. Registrar's office staff SHALL be able to add a carrier to the list or remove one.

#### Scenario: Staff add a carrier
- **GIVEN** a carrier that is not on the list
- **WHEN** registrar's office staff add it
- **THEN** the system shows it on the list of approved carriers

### Requirement: Carrier chosen from the list
The system SHALL let registrar's office staff choose the carrier of an approved loan from the list of approved carriers. It SHALL refuse any other carrier and say why. A loan's works SHALL NOT leave until the loan has a carrier.

#### Scenario: Approved carrier chosen
- **GIVEN** an approved loan and a carrier on the list
- **WHEN** staff choose that carrier for the loan
- **THEN** the system records the carrier with the loan

#### Scenario: Carrier not on the list
- **GIVEN** an approved loan and a carrier that is not on the list
- **WHEN** staff try to choose that carrier for the loan
- **THEN** the system refuses
- **AND** says that the carrier is not on the list of approved carriers

#### Scenario: Work leaves without a carrier
- **GIVEN** a work on an approved loan with a condition report and no carrier
- **WHEN** staff try to record that the work leaves the museum
- **THEN** the system refuses
- **AND** says that the loan needs a carrier first

### Requirement: Shipment and return dates
The system SHALL let registrar's office staff record the shipment date of an approved loan. The shipment date SHALL be before the exhibition opens. The system SHALL show each loan's shipment date and return date.

#### Scenario: Shipment date recorded
- **GIVEN** an approved loan for an exhibition opening on 1 March, returning on 1 June
- **WHEN** staff record a shipment date of 15 February
- **THEN** the system shows the loan shipping on 15 February and returning on 1 June

#### Scenario: Shipment after the opening
- **GIVEN** an approved loan for an exhibition opening on 1 March
- **WHEN** staff record a shipment date of 2 March
- **THEN** the system refuses
- **AND** says that the shipment date must be before the opening

### Requirement: Courier for works over €100,000
The system SHALL let registrar's office staff name a museum user as the courier of a work on an approved loan. A work worth more than €100,000 SHALL NOT leave without a courier. The system SHALL take each work's value from the collections catalogue.

#### Scenario: Valuable work without a courier
- **GIVEN** a work worth €150,000 on an approved loan, ready to leave but with no courier
- **WHEN** staff try to record that the work leaves the museum
- **THEN** the system refuses
- **AND** says that the work needs a courier from the museum

#### Scenario: Work worth exactly €100,000
- **GIVEN** a work worth €100,000 on an approved loan, ready to leave, with no courier
- **WHEN** staff record that the work leaves the museum
- **THEN** the system records the work as out on loan

### Requirement: Climate-controlled crates only for works over €200,000
The system SHALL let registrar's office staff record whether a work travels in a custom climate-controlled crate. A work worth more than €200,000 SHALL NOT leave without one. The system SHALL refuse such a crate for a work worth €200,000 or less, and say why.

#### Scenario: Very valuable work in a standard crate
- **GIVEN** a work worth €250,000 on an approved loan, ready to leave, recorded in a standard crate
- **WHEN** staff try to record that the work leaves the museum
- **THEN** the system refuses
- **AND** says that the work needs a custom climate-controlled crate

#### Scenario: Climate crate for a work worth €200,000
- **GIVEN** a work worth €200,000 on an approved loan
- **WHEN** staff record that it travels in a custom climate-controlled crate
- **THEN** the system refuses
- **AND** says that only works worth more than €200,000 travel in climate-controlled crates
