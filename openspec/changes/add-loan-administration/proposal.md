
# Proposal

## Why

The Riverside Regional Museum needs to support the registrar in preparing loan agreements and recording the handling-fee responsibility associated with artwork loans.

## What Changes

- Support preparing and maintaining loan agreements associated with artwork loans.
- Allow the registrar to consult recorded loan agreements.
- Record the borrower as responsible for paying the museum's handling fee.
- Preserve the separately defined late return fees and restoration obligations.
- Reuse the loan records defined in the existing loan-lifecycle capability without duplicating their requirements.

## Capabilities

### New Capabilities

- `loan-administration`: Support loan agreement preparation and maintenance, and record handling-fee responsibilities.

### Modified Capabilities

- None.

## Open Questions

- What is the amount of the museum's handling fee?
- How is the handling fee calculated?
- Is the handling fee applied per loan or per artwork?
- Who pays transportation, packaging, and insurance costs?
- Does the borrower's obligation to pay only the handling fee refer exclusively to ordinary loan costs?
- Which information must a loan agreement contain?
- Who must sign the loan agreement?
- When must the agreement be signed?
- Should the system generate loan agreements or only maintain existing documents?
- Should the system calculate, invoice, or track payment of handling fees?
- Can an approved loan be cancelled?
- Are there cancellation deadlines, fees, or other consequences?

## Impact

- Adds the `loan-administration` OpenSpec capability and its requirements.
- Relates to loan-lifecycle, transport-management, insurance-management, and condition-management.
- Existing loan record requirements remain unchanged.
- Existing late return fees and restoration obligations remain unchanged.
- No implementation code or external systems are affected by this specification change.
