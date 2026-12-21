# Spec Delta

## ADDED Requirements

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
