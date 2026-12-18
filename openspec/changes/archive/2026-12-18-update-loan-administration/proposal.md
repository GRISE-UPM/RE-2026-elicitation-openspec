
# Proposal

## Why

The second client interview clarified that the registrar signs loan agreements and that the museum covers insurance and transportation costs, while the borrower pays the museum's handling fee.

## What Changes

- Establish the registrar's responsibility for signing loan agreements.
- Support recording signed agreements associated with artwork loans.
- Establish the museum's responsibility for insurance and transportation costs.
- Preserve the borrower's responsibility for paying the museum's handling fee.
- Distinguish ordinary loan costs from late return fees and restoration obligations.
- Preserve all existing loan agreement preparation and consultation functionality.

## Capabilities

### New Capabilities

- None.

### Modified Capabilities

- `loan-administration`: Update loan agreement preparation and handling fee responsibility requirements to reflect signature and cost responsibilities.

## Open Questions

- What is the handling fee amount and calculation method?
- Is the handling fee applied per loan or per artwork?
- At what stage must the registrar sign the agreement?
- Are additional signatories required?
- What information must a loan agreement contain?
- Are courier and packaging expenses included in the museum's transportation costs?
- Are there exceptions to the stated distribution of ordinary loan costs?
- How are insurance responsibilities coordinated with the borrower's insurer's obligation to pay restoration costs?

## Impact

- Updates the two existing requirements in `loan-administration`.
- Preserves the existing requirement names.
- Existing late return fees and restoration obligations remain unchanged.
- No new capabilities or duplicate requirements are introduced.
- No implementation code is affected.
