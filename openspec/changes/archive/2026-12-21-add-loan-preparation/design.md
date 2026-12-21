# Design

## Context

Approved loans enter a preparation stage that combines documentation, conservation, insurance, transportation, and regional authorization. The existing loan-request and artwork capabilities provide the approved request and artwork identity. This design extends that state with preparation records and does not implement shipment execution.

## Goals / Non-Goals

**Goals:**

- Prepare loan agreements and conserve associated condition reports.
- Record insurance and transportation coordination with external providers.
- Prevent dispatch authorization when required insurance coverage is not established.
- Record the post-arrival insurance-certificate deadline and out-of-region authorization requirement.

**Non-Goals:**

- Executing physical shipment or external-provider integration.
- Automatically determining artwork valuation or insurance eligibility.
- Defining consequences not established in the elicitation.
- Determining whether the museum or borrower owns unresolved insurance responsibilities.

## Decisions

### Separate document preparation from transport preparation

Loan-document records will contain the agreement and conservator condition report. Transport-preparation records will contain insurance, shipping, regional authorization, and certificate-follow-up information. This keeps conservation evidence distinct from logistics coordination.

Alternatives considered:

- One free-form preparation record: rejected because condition evidence and logistics have different owners and lifecycle checks.
- Separate workflows for each external provider: rejected because registrar staff coordinate both as part of the same transport preparation.

### Use explicit provider and coverage records

Insurance coordination will retain the provider, coverage status, and coverage establishment. Transportation coordination will retain the shipping company and scheduling status. The system will allow transportation planning but prevent dispatch authorization until the required insurance coverage is established.

Alternatives considered:

- Store only insurance yes/no: rejected because provider and coverage timing are preparation evidence.
- Automatically mark coverage from external provider data: rejected because no provider integration is described.

### Record external deadlines rather than enforce unresolved consequences

The one-week certificate deadline will be derived from the recorded arrival date and represented as an outstanding follow-up. The system will not invent a consequence for missing the deadline.

Alternatives considered:

- Automatically cancel or penalize the loan: rejected because the consequence is unknown.
- Omit the deadline after arrival: rejected because the requirement explicitly requires it to be recorded.

### Model regional authorization as a preparation requirement

Out-of-region transport will mark the loan as requiring regional heritage authorization. In-region transport will leave this requirement unset.

Alternatives considered:

- Store authorization text in a free-form loan agreement only: rejected because staff need an explicit preparation requirement.
- Assume authorization applies to every loan: rejected because it is specifically required outside the region.

## Risks / Trade-offs

- **EUR 10,000 threshold boundary is unresolved** → Store the value and a separate unresolved decision; do not silently apply insurance below or above the boundary.
- **Insurance responsibility is unresolved** → Track provider coordination and certificate ownership without assigning responsibility to an unspecified party.
- **Missing-certificate consequence is unresolved** → Record the overdue condition and preserve it for staff follow-up.
- **Arrival date may change** → Recalculate or update the certificate deadline when the recorded arrival date changes.

## Open Questions

- Who is responsible for which insurance obligations: museum, borrower, insurance provider, shipping company, or another party?
- What is the exact insurance threshold boundary at EUR 10,000 (for example, below, at, or above the stated value)?
- What consequence applies if the borrower does not provide the insurance certificate within one week after arrival?
- What evidence or approval is required to satisfy the regional heritage authorization requirement?
- Who prepares the original pre-departure condition report?
- Elena stated that a loan request would be rejected if the insurance certificate was not provided within one week after arrival. What does rejection mean after the artwork has already been dispatched?
