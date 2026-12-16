
# Proposal

## Why

The Riverside Regional Museum's registrar's office needs a consistent way to record, review, and approve artwork loan requests while respecting submission deadlines and authorisation requirements.

## What Changes

- Support recording loan requests received by email or online form.
- Maintain exhibition details, requested artworks, requested borrowing dates, and submission timing.
- Check the minimum submission notice of 30 days before the exhibition opening.
- Support the loan request review process, which normally takes approximately 60 days.
- Require approval from the head of the registrar's office.
- Support the verification of required authorisation for artworks leaving the region.
- Identify overlapping requests and support the registrar in determining their priority.

## Capabilities

### New Capabilities

- `loan-request-management`: Record, review, and approve loan requests, including submission deadlines, regional authorisation checks, and overlapping requests.

### Modified Capabilities

- None.

## Open Questions

- How are requests submitted between 30 and 60 days before the exhibition opening handled?
- Are requests received fewer than 30 days before opening automatically rejected?
- Who obtains the authorisation for taking artworks outside the region?
- What happens when the required authorisation has not yet been granted?
- How is proximity to an artwork's return date calculated when prioritising overlapping requests?
- How are requests with equal priority handled?

## Impact

- Adds the `loan-request-management` OpenSpec capability and its requirements.
- Relates to the existing artwork-management and borrower-management capabilities.
- No implementation code or external systems are affected by this specification change.
