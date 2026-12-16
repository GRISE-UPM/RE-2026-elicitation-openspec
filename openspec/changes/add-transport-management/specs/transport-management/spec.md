# Spec Delta

## Purpose

Support the registrar in coordinating artwork shipments and tracking artwork movements from dispatch through arrival.

## ADDED Requirements

### Requirement: Shipment coordination and movement tracking
The system SHALL support the registrar in coordinating shipments and tracking artwork movements.

#### Scenario: Artwork movement is tracked
- **WHEN** an artwork shipment movement is recorded
- **THEN** the system makes the movement available for tracking

### Requirement: Museum selects an approved fine-art carrier
The system SHALL allow the museum to select the shipping company from its approved fine-art carriers.

#### Scenario: Carrier selected from approved carriers
- **WHEN** the museum selects a shipping company for an artwork shipment
- **THEN** the selected company is one of the museum's approved fine-art carriers

### Requirement: Each artwork travels in its own crate
The system SHALL require each artwork to travel in its own crate.

#### Scenario: Shipment crates are associated with individual artworks
- **WHEN** artworks are prepared for shipment
- **THEN** each artwork is associated with its own crate

### Requirement: Custom climate-controlled crates are limited by artwork value
The system SHALL allow custom climate-controlled crates only for artworks valued above 200,000 euros.

#### Scenario: Artwork value is above 200000 euros
- **WHEN** an artwork is valued above 200,000 euros
- **THEN** the artwork may travel in a custom climate-controlled crate

#### Scenario: Artwork value is 200000 euros or below
- **WHEN** an artwork is valued at or below 200,000 euros
- **THEN** the system does not allow it to travel in a custom climate-controlled crate

### Requirement: Crates are opened immediately on arrival
The system SHALL require crates to be opened immediately upon arrival.

#### Scenario: Crate arrives
- **WHEN** a crate arrives at its destination
- **THEN** the crate is opened immediately
