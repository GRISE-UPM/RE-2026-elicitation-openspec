# Proposal

## Why

Artwork loan requests currently arrive by email, making it difficult for the registrar's office to organise incoming work and respond promptly. A shared process for recording, assigning, reviewing, and following up on requests will make their progress visible and help reduce response times.

## What Changes

- Add a request management capability to record incoming artwork loan requests and their reception date.
- Restrict borrower eligibility to museums, foundations, and public institutions, using the same loan request process for each eligible borrower type.
- Support the director assigning requests to the registrar's office, and organising requests by priority and urgency, with reception date available as the current ordering basis.
- Track request review and approval, and provide reminders for incoming requests.
- Identify requests for loans that would take artworks outside the region as requiring authorisation under regional heritage law.

## Capabilities

### New Capabilities

- `loan-requests`: Recording, assignment, organisation, review, approval, and follow-up of artwork loan requests.

### Modified Capabilities

None.

## Impact

This introduces a new requirements capability for a system that will replace or supplement email-based request handling. No implementation, APIs, or dependencies are present in the repository. The detailed information required for a request, priority and urgency rules, approval authority and outcomes, reminder timing, and how regional authorisation is obtained remain to be elicited.
