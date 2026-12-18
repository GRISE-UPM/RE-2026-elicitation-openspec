# Proposal

## Why

Minimizing insurance mistakes is one of Elena's primary goals and success criteria. Tracking borrower-declared values, low-value exemptions, beneficiary naming, and post-arrival certificate deadlines manually across spreadsheets creates financial and compliance risk.

## What Changes

- Record the borrower-declared insured value for each loaned artwork.
- Enforce nail-to-nail insurance coverage from gallery departure until return to the museum wall for insured loans.
- Apply the low-value insurance exemption for works worth less than €10,000.
- Track receipt of the insurance certificate within 7 days after arrival and verify that the lending museum is named as beneficiary.
- Integrate loan insurance and financial tracking references with the museum's existing accounting system.

## Capabilities

### New Capabilities

- `loan-insurance`: Insured valuation, nail-to-nail coverage tracking, €10,000 low-value exemption, certificate deadline and beneficiary verification, and accounting integration.

### Modified Capabilities

<!-- None -->

## Impact

- Links to loans defined in `loan-requests` and artworks in `artwork-catalog`.
- Integrates with the existing museum accounting system.
- Used by registrar staff and indirectly involves borrowers and insurers.
- Open item from Session 1 to confirm in Session 2: verify the interaction between the `<€10,000` uninsured-travel exemption and nail-to-nail coverage (flagged by the interview assistant).
