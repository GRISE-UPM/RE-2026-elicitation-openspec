# Proposal

## Why

The existing artwork-loan rules cover only outgoing loans and use outdated insurance, transport, and fee assumptions. Museum staff need one controlled workflow for both incoming and outgoing loans, with explicit eligibility, custody, paperwork, privacy, status, and reporting rules.

## What Changes

- Extend `artwork-loans` to cover both incoming and outgoing loans.
- Clarify that the initial loan duration remains up to 3 calendar months and the maximum total loan duration (including the one 3-month extension) is 6 calendar months.
- Replace borrower-arranged insurance and transport with museum-covered insurance and transport.
- Require the museum to select carriers from its approved fine-art carrier list.
- Require a museum courier for works worth more than EUR 100,000.
- Require the borrower to provide the insured value and an insurance certificate naming the museum as beneficiary.
- Permit works worth less than EUR 10,000 to travel without insurance.
- Exclude the museum's most fragile and most valuable works from loan eligibility.
- Require regional heritage law authorization before a work leaves the region.
- Protect borrower personal data and retain only the data needed for the loan.
- Track required paperwork: loan agreement, condition report, insurance certificate when required, and barcode label.
- Provide per-loan status reports and a current-loans dashboard.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `artwork-loans`: Update the existing loan lifecycle and rules for incoming and outgoing loans, duration, insurance, transport, exclusions, authorization, privacy, paperwork, and status reporting.

## Impact

- Loan registration, eligibility, approval, activation, and history records
- Insurance and transport obligation records and approved carrier selection
- Regional heritage authorization records
- Borrower personal-data handling and access controls
- Paperwork completeness tracking and barcode-label records
- Per-loan status reporting and current-loans dashboard views

### Assumptions

- "Most fragile" and "most valuable" are museum-maintained risk classifications. The system evaluates those classifications rather than defining separate numeric thresholds.
- A work's insured value is the borrower-provided value used for insurance and courier decisions.
- Regional heritage authorization is a recorded approval from the authority responsible for works leaving the region.
- Personal data is limited to borrower identity and contact details needed to administer and communicate about the loan.
- A loan's initial period is up to 3 calendar months, and with the one committee-approved extension of up to 3 calendar months, the total loan duration never exceeds 6 calendar months.
