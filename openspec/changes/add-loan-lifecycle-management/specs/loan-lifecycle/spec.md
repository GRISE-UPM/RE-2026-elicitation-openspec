# Spec Delta

## Purpose

Manages approved artwork loans from agreement and departure through transport, the loan period, and return to the gallery, while tracking required insurance and condition information.

## ADDED Requirements

### Requirement: Maintain an agreement for each approved loan
The system SHALL support preparing and maintaining a loan agreement for each approved artwork loan.

#### Scenario: Agreement prepared for an approved loan
- **WHEN** an artwork loan is approved for lifecycle management
- **THEN** the system supports recording the loan agreement associated with that loan

### Requirement: Limit the initial loan duration
The system SHALL prevent an approved loan from having an agreed duration longer than six months.

#### Scenario: Loan term is within the maximum
- **WHEN** a loan agreement specifies a duration of six months or less
- **THEN** the system accepts the duration

#### Scenario: Loan term exceeds the maximum
- **WHEN** a loan agreement specifies a duration longer than six months
- **THEN** the system does not accept that duration

### Requirement: Allow one committee-approved extension
The system SHALL allow a loan to be extended once for a duration of up to three months, and only with committee approval.

#### Scenario: Committee approves an extension within the limit
- **WHEN** the committee approves an extension of three months or less for a loan that has not already been extended
- **THEN** the system records the approved extension

#### Scenario: Extension exceeds the limit or is not approved
- **WHEN** an extension is longer than three months, the loan has already been extended, or the committee has not approved the extension
- **THEN** the system does not record the extension as approved

### Requirement: Assess continuous insurance coverage
The system SHALL support recording an insurance assessment that confirms the artwork is covered from departure until its return to the gallery.

#### Scenario: Insurance covers the full loan transport period
- **WHEN** insurance is assessed for an artwork loan
- **THEN** the system records whether coverage spans from the artwork's departure through its return to the gallery

### Requirement: Use approved fine-art carriers
The system SHALL restrict selection of a shipping company for an artwork loan to the museum's approved fine-art carriers.

#### Scenario: Approved carrier is selected
- **WHEN** staff select a shipping company from the museum's approved fine-art carrier list
- **THEN** the system records that carrier for the shipment

#### Scenario: Unapproved carrier is selected
- **WHEN** staff attempt to select a shipping company that is not on the approved list
- **THEN** the system does not accept that company for the shipment

### Requirement: Use custom climate-controlled crates above the value threshold
The system SHALL require artworks valued above EUR 200,000 to travel in custom climate-controlled crates.

#### Scenario: Artwork exceeds the crate threshold
- **WHEN** an artwork valued above EUR 200,000 is prepared for transport
- **THEN** the system identifies a custom climate-controlled crate as required

#### Scenario: Artwork is at or below the crate threshold
- **WHEN** an artwork valued at or below EUR 200,000 is prepared for transport
- **THEN** the system does not require a custom climate-controlled crate on the basis of this threshold

### Requirement: Record a pre-departure condition report
The system SHALL support recording an artwork condition report before the artwork departs for a loan.

#### Scenario: Artwork is prepared for departure
- **WHEN** an artwork is prepared to depart for a loan
- **THEN** the system records the condition report prepared before departure

### Requirement: Track shipment coordination and artwork location
The system SHALL support coordinating loan shipments and tracking the artwork's location while it is away from the gallery.

#### Scenario: Artwork location changes during the loan
- **WHEN** staff record a location update for an artwork on loan
- **THEN** the system records the updated location against the loan

### Requirement: Record artwork return to the gallery
The system SHALL record when an artwork on loan is returned to the gallery.

#### Scenario: Artwork is returned
- **WHEN** staff record an artwork's return to the gallery
- **THEN** the system records the return against the loan

### Requirement: Compare return condition with the pre-departure report
The system SHALL support the conservator comparing the returned artwork's condition with its pre-departure condition report.

#### Scenario: Artwork returns to the gallery
- **WHEN** the conservator assesses an artwork returned from a loan
- **THEN** the system presents the pre-departure condition report and records the conservator's comparison

### Requirement: Record borrower damage reports within 24 hours
The system SHALL support recording borrower damage reports and whether each report was made within 24 hours of the damage.

#### Scenario: Damage is reported within 24 hours
- **WHEN** a borrower reports damage within 24 hours of the damage
- **THEN** the system records the report as within the reporting period

#### Scenario: Damage is reported after 24 hours
- **WHEN** a borrower reports damage more than 24 hours after the damage
- **THEN** the system records the report as outside the reporting period

### Requirement: Assess fees for late returns
The system SHALL assess a fee of EUR 100 for each day an artwork is returned after its agreed return date.

#### Scenario: Artwork is returned late
- **WHEN** an artwork is returned after its agreed return date
- **THEN** the system assesses a late-return fee of EUR 100 per late day

#### Scenario: Artwork is returned on time
- **WHEN** an artwork is returned on or before its agreed return date
- **THEN** the system does not assess a late-return fee
