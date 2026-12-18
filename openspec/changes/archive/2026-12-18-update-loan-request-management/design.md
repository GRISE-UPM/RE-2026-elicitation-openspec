# Design

## Context

The existing `loan-request-management` capability covers request details, submission timing, review, approval, regional authorisation, and overlapping requests. This change adds facility-report recording without changing those behaviors. See `proposal.md` and `specs/loan-request-management/spec.md`.

## Goals / Non-Goals

**Goals:**
- Support recording a borrower-provided facility report about exhibition-room climate control and security.
- Associate the report with the corresponding borrower and loan request.
- Identify when a loan request has no associated required facility report.

**Non-Goals:**
- Define environmental thresholds, security standards, deadlines, report format, or acceptance criteria.
- Make report recording or missing-report identification automatically approve or reject a loan request.
- Change existing submission, review, approval, regional authorisation, or overlapping-request behavior.

## Decisions

- Treat facility-report recording as an added loan-request capability rather than changing the existing request-capture requirement. This preserves current request fields and intake behavior.
- Associate each recorded facility report with the corresponding borrower and loan request, as specified by the current delta. Do not infer additional room-level associations or report-reuse behavior.
- Identify a missing report without inferring an automatic approval or rejection. Report assessment criteria and any effect on a loan decision remain unspecified.
- Limit report content to what is established: it demonstrates climate control and security in exhibition rooms. Do not introduce thresholds, security standards, a format, or a deadline.

## Risks / Trade-offs

- Report content details, evaluation, timing, and reuse are not defined → Record and associate the report as specified, identify its absence, and defer any further rules until clarified.

## Migration Plan

No system implementation or data migration is specified by this planning change.
