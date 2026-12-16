# Spec Delta

## Purpose

Track artwork insurance, insured values, coverage periods, and insurance certificates for artwork loans.

## ADDED Requirements

### Requirement: Insurance is tracked for travelling artworks
The system SHALL support tracking insurance for artworks that travel outside the museum gallery.

#### Scenario: Travel insurance is tracked
- **WHEN** an artwork travels outside the museum gallery
- **THEN** the system records its insurance information

### Requirement: Artworks below the insurance threshold may travel uninsured
The system SHALL allow an artwork valued below 10,000 euros to travel without insurance.

#### Scenario: Artwork valued below 10000 euros
- **WHEN** an artwork is valued below 10,000 euros
- **THEN** the artwork may travel without insurance

### Requirement: The borrower supplies the insured value
The insured value SHALL be supplied by the borrower.

#### Scenario: Borrower provides insured value
- **WHEN** the borrower provides an insured value for an artwork
- **THEN** the system records the supplied insured value

### Requirement: Insurance coverage spans the journey and return
Insurance SHALL cover the artwork from departure from the museum gallery until it is back on display at the museum.

#### Scenario: Artwork leaves the gallery
- **WHEN** an insured artwork departs from the museum gallery
- **THEN** insurance coverage begins

#### Scenario: Artwork returns to display
- **WHEN** an insured artwork is back on display at the museum
- **THEN** insurance coverage ends

### Requirement: Borrowers send insurance certificates after arrival
The borrower SHALL send the insurance certificate within one week after the artwork arrives.

#### Scenario: Certificate is sent within one week
- **WHEN** the artwork arrives and the borrower sends the insurance certificate within one week
- **THEN** the system records that the certificate was sent
