## ADDED Requirements

### Requirement: Curator in charge of the collection sets the insured value of each lent work
The system SHALL allow the curator in charge of the collection to set an insured value in euros for each work of a loan request whose status is "pending" or "approved". The system SHALL NOT record an insured value set by the borrower. The system SHALL NOT record an insured value for a work of a loan request that is refused.

#### Scenario: Curator sets the insured value of a work of an approved loan
- **GIVEN** an approved loan that includes the work with inventory number 2024.017
- **WHEN** the curator in charge of the collection sets the insured value of that work at 25,000 euros
- **THEN** the insured value of work 2024.017 for that loan is 25,000 euros

#### Scenario: Borrower tries to set the value of a work
- **GIVEN** an approved loan that includes the work with inventory number 2024.017
- **WHEN** the borrower tries to set a value of 15,000 euros for that work
- **THEN** the value is not recorded
- **AND** the borrower is told that the insured value is set by the curator in charge of the collection

#### Scenario: Curator sets the insured value of a work of a pending loan request
- **GIVEN** a loan request with the status "pending" that includes the work with inventory number 2024.017
- **WHEN** the curator in charge of the collection sets the insured value of that work at 150,000 euros
- **THEN** the insured value of work 2024.017 for that request is 150,000 euros

#### Scenario: Value is set for a work of a refused loan request
- **GIVEN** a loan request with the status "refused"
- **WHEN** the curator in charge of the collection tries to set the insured value of one of its works
- **THEN** the insured value is not recorded
- **AND** the curator is told that insured values are not set for the works of a refused request

### Requirement: Each loan has its own insurance policy
The system SHALL accept an insurance certificate for the works of a loan only if it is issued under a policy taken out for that loan. A certificate issued under an annual policy SHALL NOT be accepted, and the borrower SHALL be told that each loan must be insured by its own policy.

#### Scenario: Certificate from a policy for the loan
- **GIVEN** a work of an approved loan with an insured value of 25,000 euros
- **WHEN** the borrower sends a certificate naming the museum as beneficiary for 25,000 euros, issued under a policy taken out for that loan
- **THEN** the certificate is accepted for that work

#### Scenario: Certificate from an annual policy
- **GIVEN** a work of an approved loan with an insured value of 25,000 euros
- **WHEN** the borrower sends a certificate naming the museum as beneficiary for 25,000 euros, issued under the borrower's annual policy
- **THEN** the certificate is not accepted
- **AND** the borrower is told that each loan must be insured by its own policy, not an annual one

### Requirement: Insurance certificate is due thirty days before the work ships
For each work that requires insurance, the system SHALL expect the accepted insurance certificate no later than thirty days before the date the work is planned to ship. When that date has passed without an accepted certificate, the system SHALL show the certificate as overdue to the registrar's office.

#### Scenario: Certificate received thirty days before shipping
- **GIVEN** a work with an insured value of 25,000 euros, planned to ship on 31 March
- **WHEN** an accepted certificate for it is recorded on 1 March
- **THEN** the certificate is not shown as overdue

#### Scenario: Certificate not received thirty days before shipping
- **GIVEN** a work with an insured value of 25,000 euros, planned to ship on 31 March
- **AND** no accepted certificate has been recorded for it
- **WHEN** the registrar's office looks up the loan on 2 March
- **THEN** the certificate of that work is shown as overdue

#### Scenario: Certificate not yet due
- **GIVEN** a work with an insured value of 25,000 euros, planned to ship on 31 March
- **AND** no accepted certificate has been recorded for it
- **WHEN** the registrar's office looks up the loan on 15 February
- **THEN** the certificate of that work is shown as not received and not overdue

### Requirement: Work is insured for at least its insured value
The system SHALL accept an insurance certificate for a work only if it insures that work for at least the insured value set by the curator. A certificate that insures the work for less SHALL NOT be accepted for that work, and the borrower SHALL be told that the work must be insured for its insured value.

#### Scenario: Insured amount equals the insured value
- **GIVEN** a work of an approved loan with an insured value of 40,000 euros
- **WHEN** the borrower sends a certificate naming the museum as beneficiary that insures the work for 40,000 euros
- **THEN** the certificate is accepted for that work

#### Scenario: Insured amount is below the insured value
- **GIVEN** a work of an approved loan with an insured value of 40,000 euros
- **WHEN** the borrower sends a certificate naming the museum as beneficiary that insures the work for 30,000 euros
- **THEN** the certificate is not accepted for that work
- **AND** the borrower is told that the work must be insured for its insured value of 40,000 euros

## MODIFIED Requirements

### Requirement: Insurance certificate names the museum as beneficiary
The system SHALL accept an insurance certificate from the borrower only if it names the Riverside Regional Museum as beneficiary. A certificate that names another beneficiary SHALL NOT be accepted, and the borrower SHALL be told that the museum must be named as beneficiary.

#### Scenario: Certificate names the museum as beneficiary
- **GIVEN** an approved loan with a work whose insured value is 25,000 euros
- **WHEN** the borrower sends an insurance certificate for that work for 25,000 euros, naming the Riverside Regional Museum as beneficiary
- **THEN** the certificate is accepted for that work

#### Scenario: Certificate names the borrower as beneficiary
- **GIVEN** an approved loan with a work whose insured value is 25,000 euros
- **WHEN** the borrower sends an insurance certificate for that work that names the borrower itself as beneficiary
- **THEN** the certificate is not accepted
- **AND** the borrower is told that the certificate must name the Riverside Regional Museum as beneficiary

### Requirement: Insurance covers the work from departure until its return
The system SHALL accept an insurance certificate for a work only if its period of cover starts on or before the date the work leaves the museum and ends on or after the date the work is back in the museum.

#### Scenario: Certificate covers the whole time away
- **GIVEN** a work of an approved loan with an insured value of 25,000 euros that leaves the museum on 1 March and returns on 1 September
- **WHEN** the borrower sends a certificate naming the museum as beneficiary for 25,000 euros, valid from 1 March to 1 September
- **THEN** the certificate is accepted for that work

#### Scenario: Certificate covers only the exhibition
- **GIVEN** a work of an approved loan that leaves the museum on 1 March and returns on 1 September
- **WHEN** the borrower sends a certificate valid from 15 March to 15 August
- **THEN** the certificate is not accepted for that work
- **AND** the borrower is told that the cover must run from the work's departure until its return

### Requirement: Works worth less than ten thousand euros need no insurance
The system SHALL NOT require an insurance certificate for a work of an approved loan whose insured value is less than ten thousand euros.

#### Scenario: Work declared below ten thousand euros
- **GIVEN** a work of an approved loan with an insured value of 9,500 euros
- **AND** no insurance certificate has been sent for it
- **WHEN** the registrar's office looks up the insurance of the work on that loan
- **THEN** the work is shown as not requiring insurance

#### Scenario: Work declared at exactly ten thousand euros
- **GIVEN** a work of an approved loan with an insured value of 10,000 euros
- **AND** no insurance certificate has been accepted for it
- **WHEN** the registrar's office looks up the insurance of the work on that loan
- **THEN** the work is shown as requiring an insurance certificate that has not been received

## REMOVED Requirements

### Requirement: Borrower declares the value of each lent work
**Reason**: Interview 2: the curator in charge of the collection sets the insured value of each lent work, not the borrower.
**Migration**: Replaced by "Curator in charge of the collection sets the insured value of each lent work". Values declared by borrowers are discarded; the curator sets the insured value of each work of pending requests and of approved loans that have not shipped.

### Requirement: Insurance certificate is due one week after the work arrives
**Reason**: Interview 2: the certificate must arrive at least thirty days before the work ships, not one week after it arrives.
**Migration**: Replaced by "Insurance certificate is due thirty days before the work ships".

### Requirement: Work is insured for its declared value
**Reason**: The value is now the insured value set by the curator, not a value declared by the borrower. The rule itself does not change.
**Migration**: Replaced by "Work is insured for at least its insured value", with the same rule applied to the insured value.
