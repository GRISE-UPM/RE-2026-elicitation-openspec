# Design

## Context

The existing loan management capability needs approved-loan preparation activities. See proposal.md for the confirmed scope.

## Goals / Non-Goals

**Goals:**
- Represent insurance arrangement as part of approved-loan preparation.
- Represent loan-agreement preparation as part of approved-loan preparation.
- Represent artwork condition reporting as part of approved-loan preparation.

**Non-Goals:**
- No additional loan documents or reports.
- No responsibility assignments beyond the museum's preparation activities.
- No insurance providers, agreement fields, condition-report format, approvals, or schedules.

## Decisions

- Add the three confirmed preparation activities to the existing `loan-request-management` capability.
- Keep insurance, agreement preparation, and condition reporting as separate requirements.
- Do not infer sequencing or completion rules among the three activities.

## Risks / Trade-offs

- **Details about the preparation workflow are not confirmed** -> Keep this design focused on the three required activities and leave sequencing and timing unspecified.
