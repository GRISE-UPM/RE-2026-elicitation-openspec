# Design

## Context

See proposal.md for the motivation and specs/loan-lifecycle/spec.md for required behavior. The repository has no application, data model, carrier directory, or deployment process. The lifecycle follows an approved loan request, then ends when the artwork returns to the gallery.

## Goals / Non-Goals

**Goals:**

- Keep the approved loan as the unit for agreement, duration, committee extension, insurance, and fee tracking.
- Keep condition, value, crate, shipment, and location information associated with the relevant artwork, including when a loan contains multiple artworks.
- Maintain a traceable chronology from departure through movements and return so insurance and condition handling can be checked against the loan record.

**Non-Goals:**

- Choose a technology stack, external insurance provider, carrier integration, or tracking hardware; none is identified in the repository or request.
- Define fee day-counting, extension date arithmetic, or the start event for the damage-reporting window beyond the stated durations and amounts. Confirm these conventions before implementing those calculations.
- Automate committee deliberation or the conservator's assessment; the system records the approval and assessment outcomes.

## Decisions

- Model an approved loan as a parent record and its artworks as associated item records. This keeps loan-level dates and approvals separate from artwork-level condition, value, crate, and location data. An all-in-one loan record was considered, but it would make item-specific transport and condition handling ambiguous for multi-artwork loans.
- Record dated lifecycle events for departure, shipment updates, location changes, damage reports, and return. This provides a single history for staff to review and supports checking time-based conditions without relying on the current location alone. Storing only a current status was considered, but would lose the sequence needed for condition and timing review.
- Treat the approved fine-art carrier list as maintained museum reference data used when selecting a carrier. No external carrier lookup or dispatch integration is assumed because none is specified.
- Apply the EUR 200,000 crate threshold to each artwork's recorded value and require the specified crate above that threshold. Keeping the threshold check at item level avoids applying one artwork's value to another in a shared loan.
- Record committee approval as a prerequisite to the single extension, while retaining the approved extension duration on the loan. The system will not automate the committee's decision process.

## Risks / Trade-offs

- [Date counting rules can change the fee, extension, or damage-report outcome] → Confirm the start event, time zone, partial-day handling, and calendar-day rules before implementing calculations; preserve relevant event timestamps.
- [The carrier list may become stale] → Give the museum a clear owner and update process for the approved carrier reference data.
- [Condition comparisons need professional judgment] → Record the conservator's comparison and supporting report; do not infer a damage finding automatically.
- [A single loan can contain artworks with different handling needs] → Keep value, crate, condition, and location records at artwork level.

## Migration Plan

No existing software or data is present in the repository, so no migration or rollback sequence can be specified. If active loans must be entered at launch, define which agreement, insurance, condition, shipment, and location records are required for each one.

## Open Questions

- Does the six-month maximum loan duration include the committee-approved extension?
- Is there a deadline for requesting an extension? Elena's answers were uncertain or contradictory.
- Who approves the loan itself, separate from the committee approval for an extension?
- What event starts the borrower's 24-hour damage-reporting period, and how are late-fee days counted?
- What transport or packaging requirements apply to artworks valued at or below EUR 200,000?
