# Proposal

## Why

The second client interview established that insurance certificates must name Riverside Regional Museum as the beneficiary. The insurance-management capability needs to support recording and checking this beneficiary while preserving the existing insurance rules.

## What Changes

- Require insurance certificates to name Riverside Regional Museum as beneficiary.
- Support recording and checking the beneficiary named on an insurance certificate.
- Preserve the existing insurance exemption, borrower-supplied insured value, coverage period, and one-week certificate submission deadline.
- Do not add penalties, automatic rejection behavior, or other insurance obligations.

## Capabilities

### New Capabilities

### Modified Capabilities
- `insurance-management`: Add the certificate beneficiary requirement and system support to record and check it.

## Open Questions

- Should beneficiary checking accept only the exact name “Riverside Regional Museum,” or are alternate legal names or formatting variations acceptable?
- What should the system do with the result of a beneficiary check? No rejection, penalty, or other consequence is defined by this proposal.

## Impact

- Updates the existing `insurance-management` capability only.
- Does not change the below-10,000-euro insurance exemption, borrower-supplied insured value, coverage period, or certificate submission deadline.
