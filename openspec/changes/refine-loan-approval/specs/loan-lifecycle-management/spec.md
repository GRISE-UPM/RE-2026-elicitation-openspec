# Spec Delta

## MODIFIED Requirements

### Requirement: Loan extension approval
The system SHALL allow a loan to be extended only once, for no more than three months, and only with committee approval.

#### Scenario: Extension is approved
- **WHEN** an extension of three months or less receives committee approval for a loan with no previous approved extension
- **THEN** the system records the approved extension and updates the loan end date

#### Scenario: Second extension is requested
- **WHEN** staff attempt to approve another extension for a loan that has already been extended
- **THEN** the system prevents the additional extension

#### Scenario: Extension exceeds duration limit
- **WHEN** an extension exceeds three months
- **THEN** the system prevents approval of that extension and identifies the duration limit

#### Scenario: Committee approval is missing
- **WHEN** an extension has not received committee approval
- **THEN** the system does not update the loan end date

#### Scenario: Extension interacts with the six-month maximum
- **WHEN** staff evaluate whether an extended loan remains within the maximum loan period
- **THEN** the system preserves whether extensions count toward the six-month maximum as unresolved
