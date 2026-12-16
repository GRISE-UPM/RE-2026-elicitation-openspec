# Proposal

## Why

The registrar needs support preparing loan agreements and maintaining accurate records for artwork loans. The system also needs to reflect the handling-fee responsibility stated for ordinary loan arrangements without assuming an amount or calculation method.

## What Changes

- Add support for the registrar in preparing loan agreements and maintaining loan records.
- Record that, for ordinary loan arrangements, the borrower pays the museum's handling fee.
- Keep the handling-fee amount and calculation method, agreement contents, and signature process unresolved until clarified.
- Preserve the separately defined late-return fee and damage obligations; this change does not replace or remove them.

## Capabilities

### New Capabilities
- `loan-administration`: Support loan agreement preparation, loan record maintenance, and the handling-fee responsibility for ordinary loan arrangements.

### Modified Capabilities

## Open Questions

- What is the amount of the museum's handling fee, and how is it calculated?
- What qualifies as an ordinary loan arrangement?
- Which information must a loan agreement contain?
- Who must sign a loan agreement, and what is the signature process?
- Should the system only record handling-fee responsibility, or also calculate, invoice, or track payment of the fee?
- Does "the borrower only pays the handling fee" describe ordinary loan costs only, separate from the confirmed late-return fee and damage obligations?
- Are any additional loan-record details needed beyond the fields already defined in `loan-lifecycle`?

## Impact

- Adds the `loan-administration` capability.
- Relates to the existing `loan-lifecycle` specification, which continues to define loan-record fields and the separate late-return fee, and to `condition-management`, which defines damage obligations.
- No existing requirements are modified.
