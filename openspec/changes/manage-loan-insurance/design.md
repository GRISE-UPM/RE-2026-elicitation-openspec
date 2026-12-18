# Design

## Context

See proposal.md for the motivation. The existing loan lifecycle tracks shipment and return events, while the existing loan documents capability stores associated loan materials. This change adds insurance-specific data to the loan domain without introducing insurer accounts or claims workflows.

## Goals / Non-Goals

**Goals:**
- Associate an insured value with each artwork loan.
- Record a coverage period bounded by recorded departure and return events.
- Record the insurance outcome when the artwork is lost.

**Non-Goals:**
- Determining loss, damage responsibility, or claims investigation.
- Recording insurer names or insurer-user accounts.
- Implementing claim submission or payment processing.
- Defining replacement artwork or compensation behavior.

## Decisions

- Store insured value and coverage outcomes as attributes associated with the loan because they describe the loan and have no separate lifecycle confirmed by the interview.
- Derive the coverage start and end timestamps from existing loan departure and return events rather than accepting unlinked free-text dates.
- Store a loss outcome with the insured value so it remains available as a recorded result when the artwork is marked lost.
- Keep currency and validation rules for the insured value implementation-specific unless confirmed in a later interview; the value remains borrower-provided data.

## Risks / Trade-offs

- [Lifecycle event semantics] If the system does not distinguish the museum gallery departure from the final outbound shipment, coverage could start at the wrong event. Mitigation: use the existing lifecycle event that explicitly represents the artwork leaving the museum and expose that boundary in implementation tests.
- [Loss status ambiguity] A lost artwork may be recorded differently from a delayed or missing shipment. Mitigation: add a dedicated loss status or outcome only if the existing lifecycle vocabulary supports a confirmed loss event.
- [Payment verification] Recording insurer payment is not the same as proving funds were received. Mitigation: represent the recorded insured-value payment outcome separately from financial settlement verification.

## Migration Plan

- Add insurance fields or a linked insurance record to loans for existing and new records.
- Backfill no values for existing loans where insured value or coverage events are unavailable; do not infer historical insurance terms.
- Preserve existing loan lifecycle and document behavior while introducing the optional insurance data.
- Roll back by disabling the insurance record integration and retaining it without using it for existing loan decisions.
