# Proposal

## Why

Museum staff need a controlled process for handling outgoing artwork loan requests so that only eligible institutions can submit timely requests and each request receives a consistent review and final decision.

## What Changes

- Add a workflow for museums, foundations, and public institutions to submit outgoing artwork loan requests.
- Add eligibility and submission-deadline checks, including the requirement that requests be submitted at least 90 days before the exhibition opening.
- Add staff tools to review submitted requests and record a review outcome.
- Add a 60-day review period and require final approval by the head of the registrar's office.
- Preserve a clear audit trail of submission, review, and approval decisions.

## Capabilities

### New Capabilities
- `artwork-loans`: Manage eligible institution registration, outgoing artwork loan submissions, staff review, 60-day review tracking, and final registrar approval.

### Modified Capabilities

None. This is a new capability with no existing main specification to modify.

## Impact

- Museum loan-request workflow and records
- Institution eligibility and artwork request data
- Staff review and approval permissions
- Exhibition-opening date and deadline validation
- User-facing request submission and review interfaces
- Audit and reporting records

### Assumptions

- A 60-day review period starts when staff begin the review of a complete submission.
- Final approval means the head of the registrar's office makes the final decision after the staff review.
- Institutions can submit only if they are museums, foundations, or public institutions; the submitted institution type and identity must be retained.
