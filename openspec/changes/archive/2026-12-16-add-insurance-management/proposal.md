
# Proposal

## Why

The Riverside Regional Museum needs a consistent way to track artwork insurance, borrower-supplied insured values, required coverage periods, and insurance certificate deadlines.

## What Changes

- Maintain insurance information for insured and uninsured artworks.
- Recognise the insurance exemption for artworks valued strictly below 10,000 euros.
- Record the insured value supplied by the borrower.
- Track the required insurance coverage period from departure from the museum gallery until the artwork is back on display.
- Track insurance certificate submissions against the deadline of one week after arrival.
- Identify late and outstanding insurance certificates without introducing unconfirmed penalties.

## Capabilities

### New Capabilities

- `insurance-management`: Track artwork insurance information, insurance exemptions, insured values, coverage periods, and certificate submissions.

### Modified Capabilities

- None.

## Open Questions

- Is insurance mandatory in every case for artworks valued at 10,000 euros or more?
- Does the museum verify the value declared by the borrower?
- Is the value used to determine insurance exemption the same as the insured value supplied by the borrower?
- How is insurance coverage verified before departure if the certificate is submitted after arrival?
- Does the certificate deadline refer specifically to arrival at the borrowing institution?
- What happens if the insurance certificate is submitted late or is never submitted?
- Who pays for restoration when an uninsured artwork is damaged?
- Who is responsible for paying insurance premiums?

## Impact

- Adds the `insurance-management` OpenSpec capability and its requirements.
- Relates to artwork-management, borrower-management, and loan-lifecycle.
- No implementation code or external systems are affected by this specification change.
