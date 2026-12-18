
# Proposal

## Why

The second client interview established that insurance certificates must name Riverside Regional Museum as the beneficiary. The insurance-management specification needs to reflect this obligation.

## What Changes

- Require insurance certificates to name Riverside Regional Museum as the beneficiary.
- Support recording the beneficiary associated with an insurance certificate.
- Support checking whether the beneficiary requirement is satisfied.
- Identify incorrect or missing beneficiaries without introducing unconfirmed penalties or rejection procedures.
- Preserve all existing insurance requirements.

## Capabilities

### New Capabilities

- None.

### Modified Capabilities

- `insurance-management`: Add the insurance certificate beneficiary requirement and support recording and checking the named beneficiary.

## Open Questions

- Are equivalent legal names or formatting variations acceptable when identifying Riverside Regional Museum as the beneficiary?
- Who is responsible for verifying the certificate beneficiary?
- What happens if an insurance certificate names an incorrect beneficiary or does not name one?
- Should beneficiary verification be performed manually or automatically?

## Impact

- Updates the existing `insurance-management` capability.
- Adds one requirement concerning insurance certificate beneficiaries.
- Preserves the insurance exemption for artworks valued strictly below 10,000 euros.
- Preserves the borrower-supplied insured value, coverage period, and certificate submission deadline of one week after arrival.
- No existing requirements are modified.
- No implementation code is affected.
