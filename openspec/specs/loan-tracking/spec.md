# loan-tracking Specification

## Purpose

Lets the registrar's office see, at any time, the state of each loan and where each work is.

## Requirements

### Requirement: Current state of each loan
The system SHALL show each loan's current state: pending a decision, approved, rejected, out on loan or returned. A loan SHALL be approved once every approval it needs is given. A loan SHALL be out on loan once any of its works has left, and returned once all of them are back.

#### Scenario: Approved loan
- **GIVEN** a loan request that has every approval it needs
- **AND** none of its works has left
- **WHEN** a user looks at the loan
- **THEN** the system shows it as approved

#### Scenario: Approved by the head only
- **GIVEN** a loan request the head of the registrar's office has approved
- **AND** the committee has not yet decided
- **WHEN** a user looks at the loan
- **THEN** the system shows it as pending a decision

#### Scenario: One of two works has left
- **GIVEN** an approved loan of two works
- **AND** one work has left the museum
- **WHEN** a user looks at the loan
- **THEN** the system shows it as out on loan

#### Scenario: All works are back
- **GIVEN** a loan whose two works have both come back
- **WHEN** a user looks at the loan
- **THEN** the system shows it as returned

### Requirement: Where each work is
The system SHALL show where each work is: at the museum, or out on loan at a named borrower.

#### Scenario: Work out on loan
- **GIVEN** a work that has left the museum on a loan to the City Museum
- **WHEN** a user looks at the work
- **THEN** the system shows it as out on loan at the City Museum

#### Scenario: Work back at the museum
- **GIVEN** a work that has come back from a loan
- **WHEN** a user looks at the work
- **THEN** the system shows it as at the museum

### Requirement: History of every loan
The system SHALL keep, for every work on every loan, the borrower, the date the work was lent and the date it was returned. The system SHALL NOT delete this history, including after the loan is returned.

#### Scenario: Returned loan stays in the history
- **GIVEN** a work lent to the City Museum on 15 February and returned on 3 June
- **WHEN** a user looks at the work's loan history a year later
- **THEN** the system shows the City Museum, lent on 15 February, returned on 3 June

#### Scenario: Same work lent twice
- **GIVEN** a work lent to the City Museum in 2025 and to a foundation in 2026
- **WHEN** a user looks at the work's loan history
- **THEN** the system shows both loans with their dates

### Requirement: Page listing all loans
The system SHALL show every signed-in user one page listing all loans, one line per work on each loan, with the work's name, the borrower's name, the date lent and the date returned. A date that has not happened yet SHALL be left blank.

#### Scenario: Loan of two works
- **GIVEN** a loan of two works to the City Museum, both lent on 15 February, one returned on 3 June
- **WHEN** a user opens the loans page
- **THEN** the page shows two lines for the City Museum, both lent on 15 February
- **AND** one returned on 3 June and one with no return date

#### Scenario: Approved loan not yet lent
- **GIVEN** an approved loan whose work has not left
- **WHEN** a user opens the loans page
- **THEN** the page shows the work and the borrower with no dates
