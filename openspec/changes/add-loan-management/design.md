# Design

## Context

The change adds a structured loan-request lifecycle to the museum's existing artwork and loan-management domain. The proposal and capability delta define eligibility, review, approval, and preparation behavior. Existing artwork records and loan history remain the source of artwork identity and loan context.

## Goals / Non-Goals

**Goals:**
- Represent the complete request lifecycle and preserve review and decision evidence.
- Enforce eligible borrower types and role-based workflow transitions.
- Make approval contingent on the required director and specialist input.
- Transition approved requests to loan-document preparation without skipping review.

**Non-Goals:**
- Creating loan agreements or shipping documentation beyond initiating preparation.
- Automated assessment of artwork condition or conflict data.
- External institution-directory integration.
- Changing the existing artwork-location or loan-history behavior.

## Decisions

### Model the request with explicit statuses
A loan request will have a controlled status such as pending review, pending approval, approved, or declined. Valid transitions will be enforced, and every status-changing operation will record the acting role and decision time.

Alternatives considered:
- Status derived from separate review and approval records: rejected because it can leave ambiguous lifecycle state.
- Free-text request state: rejected because it cannot enforce preparation eligibility.

### Store review and approval evidence separately from request data
The request stores institutional and requested-loan details. A registrar review stores policy, expertise, feasibility, exhibition, and condition findings. An approval record stores the approver, director consultation, curator and conservator input, and final outcome.

Alternatives considered:
- A single free-text review field: rejected because required factors could be omitted.
- Overwriting the request with final notes: rejected because it would discard the review trail.

### Apply role gates at workflow operations
Registrar staff may submit review recommendations, while only the head of the registrar's office may make final approval decisions. Preparation may only begin for approved requests.

Alternatives considered:
- UI-only permissions: rejected because backend workflow enforcement is required.
- Permit the registrar to approve: rejected because it conflicts with the final-approval responsibility.

### Use immutable lifecycle records
Submitted reviews and decisions will be retained as records rather than overwritten. Corrections, if allowed later, will create a new record or follow an explicit superseding action rather than deleting history.

Alternatives considered:
- Editable review and decision rows: rejected because it weakens auditability.
- Deleting superseded records: rejected because the museum would lose the history of the decision process.

## Risks / Trade-offs

- **Institution type is missing or ambiguous** → Require a defined borrower type and reject unsupported values.
- **Director or specialist input arrives outside the system** → Capture the consultation/input status and identifying notes during approval.
- **Museum policies change during review** → Retain the policy context used for the recorded review.
- **Artwork condition or exhibition conflicts change before approval** → Require the registrar to review current information before advancing the request.

## Migration Plan

Introduce the loan-request, review, decision, and preparation entities before exposing the workflow. No existing loan data migration is required by the request. Existing loan-history records remain unchanged and are not backfilled as requests.
