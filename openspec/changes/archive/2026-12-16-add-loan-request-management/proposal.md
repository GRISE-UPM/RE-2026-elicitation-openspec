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

## Open Questions

- Is there a minimum advance period for submitting a loan request? Elena's answers about a 30-day deadline were uncertain or contradictory; do not treat that deadline as a system rule until clarified.
- Who has authority to approve or decline a loan request, and what decision outcomes or stages are used?
- What information is required when a request is received, and are requests entered manually from email or captured automatically?
- How are priority and urgency assessed beyond the current reception-date ordering?
- Who receives reminders, when are they sent, and when do they stop?
- What evidence and process are required for regional heritage authorisation?

The 60-day request review duration describes the current process; it is not a system constraint.
