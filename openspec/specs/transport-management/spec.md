# transport-management Specification

## Purpose

Support transport arrangements according to the elicited artwork value thresholds.

## Requirements

### Requirement: Museum courier

The system SHALL support the requirement for a museum courier when an artwork is worth more than 100,000 euros.

#### Scenario: Artwork above 100,000 euros
- **WHEN** an artwork is worth more than 100,000 euros
- **THEN** a museum courier SHALL be required

### Requirement: Approved fine-art carrier

The system SHALL support selection of a shipping company from the museum’s approved fine-art carriers for an artwork worth less than 100,000 euros.

#### Scenario: Artwork below 100,000 euros
- **WHEN** an artwork is worth less than 100,000 euros
- **THEN** the shipping company SHALL be selected from the museum’s approved fine-art carriers

### Requirement: Climate-controlled custom crates

The system SHALL support the requirement for custom crates with climate control when an artwork is worth more than 200,000 euros.

#### Scenario: Artwork above 200,000 euros
- **WHEN** an artwork is worth more than 200,000 euros
- **THEN** custom crates with climate control SHALL be required

#### Scenario: Exactly 200,000 euros
- **WHEN** an artwork is worth exactly 200,000 euros
- **THEN** the more-than-200,000-euro custom-crate rule SHALL NOT apply to that artwork

#### Scenario: Between the thresholds
- **WHEN** an artwork is worth more than 100,000 euros and less than 200,000 euros
- **THEN** a museum courier SHALL be required
- **AND** the more-than-200,000-euro custom-crate rule SHALL NOT apply

#### Scenario: Exactly 100,000 euros
- **WHEN** an artwork is worth exactly 100,000 euros
- **THEN** neither the more-than-100,000-euro courier rule nor the less-than-100,000-euro carrier-selection rule SHALL apply by virtue of that value

