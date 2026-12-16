# Design

## Context

This is a greenfield museum workflow, with no existing implementation or main specifications. See `proposal.md` for the business motivation and scope. The implementation must support a submission process, staff review queue, review deadline tracking, and a registrar-head-only final decision.

## Goals / Non-Goals

**Goals:**
- Model institution eligibility and submission timing as enforceable validation rules.
- Represent the loan lifecycle with submission, review, and final decision states.
- Restrict final approval to the registrar-head role and preserve decision history.
- Make review-deadline state visible to authorized staff.

**Non-Goals:**
- Physical artwork tracking, insurance management, transport booking, or contract generation.
- Public institution accreditation beyond the three accepted institution types.
- Notifications, integrations, or reporting formats not required by the loan workflow.
- Automatic approval or rejection at the 60-day deadline.

## Decisions

- Use an explicit loan-request status lifecycle: `submitted`, `under_review`, `approved`, and `rejected`. Staff registration moves an eligible request into the review queue; registration may also mark it `under_review` according to the chosen implementation, but the review start must be stored once explicitly.
- Store institution type and identity on each request snapshot rather than treating them only as a live lookup. This preserves the facts used for the eligibility decision.
- Store `reviewStartedAt`, `reviewDeadlineAt`, and `finalDecisionAt` separately. `reviewDeadlineAt` is set to the review start plus 60 calendar days, so the deadline is stable even if data is edited.
- Submit-time validation calculates the difference between the submission time and the exhibition opening date by calendar date. A request is eligible when the difference is at least 90 calendar days.
- Keep staff review outcomes separate from the final decision. The staff outcome may recommend approval or rejection, but only the registrar head can set the final status.
- Enforce permissions at the workflow boundary, not only in the interface. The application must verify that the final-decision operation is performed by the registrar-head role and that staff review is complete.
- Append decision and state-change records to an immutable audit history instead of overwriting earlier actions.

Alternatives considered:
- Deriving the review deadline dynamically from submission time was rejected because the specification defines review to start when staff begin work, not when a request is submitted.
- Allowing one combined staff/final approval action was rejected because it would not preserve the two distinct review gates.
- Automatic deadline-based decisions were rejected because the requirements state a review period but do not define an outcome when the deadline expires.

## Risks / Trade-offs

- [Eligibility data may change after submission] -> Snapshot institution identity and type on the request and record eligibility at submission.
- [Different time zones or date handling could shift the 90/60-day boundaries] -> Compare calendar dates using the museum's configured timezone and store the display date and calculated deadline together.
- [Staff may start review before a request is complete] -> Require all required submission fields to be complete before the `under_review` state is available.
- [Unauthorized UI access could bypass workflow controls] -> Enforce role checks and state transitions in the application service or server-side API.
- [A deadline passes without action] -> Mark the request as overdue for visibility without changing the final decision status.

## Migration Plan

As this is a greenfield workflow, deploy the data model and workflow without migrating existing loan records. If a later system provides legacy records, import them as read-only or completed historical requests and do not infer eligibility or registrar decisions that are not present in the source.

## Open Questions

- Which fields constitute a complete outgoing loan request beyond institution, artwork, and exhibition-opening date?
- What review outcome values should staff record, and is staff review a recommendation or a separate acceptance stage?
