# Design

## Context

See proposal.md for the motivation and specs/loan-requests/spec.md for the required behavior. The repository contains only the exercise README: there is no existing application, data model, integration, or deployment architecture to extend. Requests are currently received by email. The 60-day review duration is current process information, not a system constraint.

## Goals / Non-Goals

**Goals:**

- Define a coherent request lifecycle that can support recording, assignment, office review, decision recording, reminders, and an authorisation flag.
- Preserve reception date as the initial queue ordering basis, as described in the request.
- Keep the design independent of a particular interface, database, or technology until the implementation context is known.

**Non-Goals:**

- Specify the legal authorisation procedure, decide loan approval policy, or define reminder schedules without domain input.
- Automate email intake or integrate with regional authorities in this change; these are not specified by the source request.

## Decisions

- Treat an incoming request as the central unit of work. Its record needs to associate the borrower type, requested artwork(s), reception date, assignment, review/decision information, reminder state, and whether regional authorisation is required. The exact mandatory fields and retention rules need domain confirmation.
  - Alternative considered: model each workflow stage as a separate record. That adds complexity without evidence of separate ownership or lifecycles.
- Keep borrower eligibility and regional departure as explicit request-level checks. All eligible borrower types use the same workflow; a request involving an artwork leaving the region carries an authorisation requirement.
  - Alternative considered: separate workflows by borrower type or departure destination. The request explicitly establishes one common borrower process and only a conditional authorisation requirement.
- Start with reception-date ordering for the registrar's queue. The request mentions organising by priority and urgency but identifies reception date as the current basis; no independent priority scale or urgency rules are defined.
  - Alternative considered: introduce configurable priority and urgency scores now. This would invent policy and needs elicitation.
- Record review and the approval decision as distinct workflow information. Do not prescribe who approves, the decision vocabulary, or whether approval is sequential with legal authorisation until the museum confirms its process.
  - Alternative considered: assume the director is the approver or treat legal authorisation as approval. Neither is supported by the request.
- Provide reminders associated with requests that need attention, without choosing a schedule, recipient, or delivery channel. These are policy and operational choices not supplied by the source.
  - Alternative considered: set a default reminder interval. This would create an unsupported response-time policy.

## Risks / Trade-offs

- [Reception date alone may not represent actual priority or urgency] → Use it as the initial ordering basis and confirm whether staff need explicit priority or urgency values during elicitation.
- [Approval, reminder, and legal authorisation rules are underspecified] → Confirm decision roles and statuses, reminder recipients and cadence, and the evidence or process for regional authorisation before implementation.
- [Email remains the stated intake channel but automated capture is undefined] → Confirm whether staff enter requests manually or expect email integration before selecting implementation components.

## Migration Plan

No existing software or data is present in the repository, so no migration or rollback sequence can be specified. If historical email requests must be brought into a future system, define the import scope and ownership before implementation.

## Open Questions

- Which request and borrower details must be captured, and which are mandatory at intake?
- Does the registrar's office assign explicit priority or urgency values, or is reception-date ordering sufficient?
- Who can review and approve requests, what outcomes can be recorded, and how do legal authorisation and loan approval relate?
- When should reminders be issued, to whom, through which channel, and when should they stop?
- How is a regional departure determined, and what authorisation evidence or status must be recorded?
- Should requests be entered manually from email, or should the future system ingest email directly?
