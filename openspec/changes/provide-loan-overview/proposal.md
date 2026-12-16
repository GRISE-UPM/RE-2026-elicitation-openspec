# Proposal

## Why

Registrar staff need one place to see every loan's current status and due date, and to consult related information held by the museum's collections catalogue and accounting system. An automatic catalogue availability check at request submission will help staff identify unavailable artworks earlier.

## What Changes

- Add a registrar dashboard listing all loans with their current lifecycle status and due date.
- Integrate with the collections catalogue to check artwork availability when a loan request is submitted, reject requests that are unavailable or cannot be validated, and publish loan-status changes.
- Integrate with the accounting system to exchange loan-related financial information and make it available to registrar staff.
- Assume the loan system publishes each loan-status change to the collections catalogue and exchanges loan-associated financial information in both directions with accounting. Confirm exact financial fields and external identifier mappings with the system owners before implementation.

## Capabilities

### New Capabilities
- `loan-overview`: Show registrar staff all loans with each loan's status and due date.
- `collections-catalogue-integration`: Check artwork availability at request submission and exchange loan-status information with the collections catalogue.
- `accounting-integration`: Make loan-related financial information available from the accounting system.

### Modified Capabilities

None.

## Impact

This is a greenfield requirements exercise; the repository contains specifications and interview guidance, not application code or API definitions. The change defines behavior for the registrar dashboard and integrations with the collections catalogue and accounting system. Exact accounting fields and external identifier mappings remain to be confirmed before implementation.
