# Design

## Context

The existing `loan-request-management` capability covers request details, submission timing, review, approval, regional authorisation, and overlapping requests. This change adds facility-report recording without changing those behaviors. See `proposal.md` and `specs/loan-request-management/spec.md`.

## Goals / Non-Goals

**Goals:**
- Support recording a borrower-provided facility report about exhibition-room climate control and security.
- Keep report recording separate from request decisions unless those effects are clarified.

**Non-Goals:**
- Define environmental thresholds, security standards, deadlines, report format, or acceptance criteria.
- Make report recording automatically approve, reject, or otherwise change a loan request.
- Change existing submission, review, approval, regional authorisation, or overlapping-request behavior.

## Decisions

- Treat facility-report recording as an added loan-request capability rather than changing the existing request-capture requirement. This preserves current request fields and intake behavior.
- Limit the system behavior to recording the report. An alternative would be to assess it or make it a request gate, but the interview did not define standards or decision consequences.
- Leave report association details unresolved rather than assuming whether the report belongs to a borrower, an exhibition, a particular request, or specific rooms.

## Risks / Trade-offs

- Report content, association, and evaluation are not defined → Record the report without imposing a format, assessment outcome, or approval effect until clarified.

## Migration Plan

No system implementation or data migration is specified by this planning change.
