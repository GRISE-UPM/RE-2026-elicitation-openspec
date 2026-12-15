# Proposal

## Why

Borrowers sometimes want to keep the artworks longer than agreed. The museum allows a loan to be extended only under strict conditions, and the registrar needs the system to apply them.

## What Changes

- The registrar can record a borrower's request to extend a loan.
- A loan can be extended only once, by at most three months, and only if the committee approves.
- When an extension is approved, the loan's return date changes accordingly.

## Capabilities

### New Capabilities
- `loan-extension`: handling requests to extend a loan's return date and applying the museum's extension rules.

### Modified Capabilities
<!-- None. -->

## Open points (to clarify in interview 2)

- Elena contradicted herself on whether an extension can be requested after the return date has passed (she said both "yes" and "no"). This change deliberately does not specify any deadline for requesting an extension.
- Who sits on the committee, and how its decision reaches the registrar.

## Impact

New capability. It changes the return date of loans defined by `loan-lifecycle`.
