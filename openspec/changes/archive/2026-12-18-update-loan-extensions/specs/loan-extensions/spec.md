## MODIFIED Requirements

### Requirement: Borrower asks to extend an approved loan
The system SHALL allow a borrowing institution to ask to extend a loan whose request has the status "approved". The extension request SHALL state the new return date it asks for. A valid extension request SHALL be recorded as pending a decision by the loans committee. The system SHALL NOT record an extension request once the loan's return date has passed. The system SHALL NOT record an extension request for a loan request that is pending or refused.

#### Scenario: Extension of an approved loan is asked for
- **GIVEN** an approved loan that returns on 1 June
- **AND** today is 15 April
- **WHEN** the borrower asks to extend it until 1 July
- **THEN** the extension request is recorded with the status "pending"
- **AND** the extension request appears among the extension requests awaiting a decision by the loans committee

#### Scenario: Extension asked after the return date has passed
- **GIVEN** an approved loan that returned on 1 June according to its return date
- **AND** today is 5 June
- **WHEN** the borrower asks to extend it until 1 August
- **THEN** the extension request is not recorded
- **AND** the borrower is told that an extension must be asked for at least thirty days before the loan's return date

#### Scenario: Extension of a loan request that is still pending
- **GIVEN** a loan request with the status "pending"
- **WHEN** the borrower asks to extend it
- **THEN** the extension request is not recorded
- **AND** the borrower is told that only an approved loan can be extended

#### Scenario: Extension of a refused loan request
- **GIVEN** a loan request with the status "refused"
- **WHEN** the borrower asks to extend it
- **THEN** the extension request is not recorded
- **AND** the borrower is told that only an approved loan can be extended

### Requirement: Extension takes effect only once approved
The system SHALL change a loan's return date to the new return date of its extension request only when that extension request is approved. While the extension request is pending, and if it is refused, the loan SHALL keep its current return date.

#### Scenario: Extension request is pending
- **GIVEN** an approved loan that returns on 1 June
- **AND** a pending extension request until 1 August
- **WHEN** the registrar's office looks up the loan
- **THEN** the loan's return date is 1 June

#### Scenario: Extension request is approved
- **GIVEN** an approved loan that returns on 1 June
- **AND** a pending extension request until 1 August
- **WHEN** the loans committee approves the extension request
- **THEN** the extension request has the status "approved"
- **AND** the loan's return date is 1 August
- **AND** the extension request no longer appears among the extension requests awaiting a decision

#### Scenario: Extension request is refused
- **GIVEN** an approved loan that returns on 1 June
- **AND** a pending extension request until 1 August
- **WHEN** the loans committee refuses the extension request
- **THEN** the extension request has the status "refused"
- **AND** the loan's return date is 1 June
- **AND** the extension request no longer appears among the extension requests awaiting a decision

## ADDED Requirements

### Requirement: Extension is asked for at least thirty days before the return date
The system SHALL record an extension request only if the borrower asks for it at least thirty days before the loan's current return date. A request asked for later, including after the return date has passed, SHALL NOT be recorded, and the borrower SHALL be told that an extension must be asked for at least thirty days before the loan's return date.

#### Scenario: Extension asked exactly thirty days before the return date
- **GIVEN** an approved loan that returns on 1 June
- **AND** today is 2 May
- **WHEN** the borrower asks to extend it until 1 July
- **THEN** the extension request is recorded with the status "pending"

#### Scenario: Extension asked less than thirty days before the return date
- **GIVEN** an approved loan that returns on 1 June
- **AND** today is 15 May
- **WHEN** the borrower asks to extend it until 1 July
- **THEN** the extension request is not recorded
- **AND** the borrower is told that an extension must be asked for at least thirty days before the loan's return date

### Requirement: Loans committee decides on extension requests
The system SHALL allow only the loans committee to approve or refuse a pending extension request. No single member of the museum's staff, including the head of the registrar's office, SHALL approve or refuse an extension request alone.

#### Scenario: Head of the registrar's office tries to approve an extension alone
- **GIVEN** a pending extension request
- **WHEN** the head of the registrar's office tries to approve it
- **THEN** the extension request stays pending
- **AND** the head of the registrar's office is told that the loans committee decides on extension requests

#### Scenario: Head of the registrar's office tries to refuse an extension alone
- **GIVEN** a pending extension request
- **WHEN** the head of the registrar's office tries to refuse it
- **THEN** the extension request stays pending
- **AND** the head of the registrar's office is told that the loans committee decides on extension requests
