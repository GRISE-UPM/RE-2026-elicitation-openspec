# Proposal

## Why

Museum staff rely on paper files and spreadsheets to manage outgoing artwork loans, leading to lost requests, misplaced paperwork, and delays. They need a controlled process for handling outgoing artwork loan requests so that only eligible institutions can submit timely requests and each request receives a consistent review and final decision.

## What Changes

- Add a workflow for museum staff to register outgoing artwork loan requests received from museums, foundations, and public institutions.
- Add eligibility and submission-deadline checks, including the requirement that requests arrive at least 90 days before the exhibition opening.
- Add staff tools to review registered requests and record a review outcome.
- Add a 60-day review period and require final approval by the head of the registrar's office.
- Preserve a clear audit trail of submission, review, and approval decisions.

## Capabilities

### New Capabilities
- `artwork-loans`: Manage eligible institution registration, outgoing artwork loan request entry, staff review, 60-day review tracking, and final registrar approval.

### Modified Capabilities

None. This is a new capability with no existing main specification to modify.

## Impact

- Museum loan-request workflow and records
- Institution eligibility and artwork request data
- Staff review and approval permissions
- Exhibition-opening date and deadline validation
- User-facing request registration and review interfaces
- Audit and reporting records

### Assumptions

- Borrowing institutions send requests externally, and authorized museum staff register them in the system.
- A 60-day review period starts when staff begin the review of a complete request.
- Final approval means the head of the registrar's office makes the final decision to approve or reject a loan.
- Requests can be registered only if the borrower is a museum, foundation, or public institution; the submitted institution type and identity must be retained.
