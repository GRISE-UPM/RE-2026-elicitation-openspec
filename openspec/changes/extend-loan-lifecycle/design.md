# Design

## Context

This refinement updates existing lifecycle and document-preparation capabilities. It adds late-return and loss/damage outcomes plus a borrower arrival condition report while preserving the 24-hour damage report rule and conservator return comparison.

## Goals / Non-Goals

**Goals:**
- Record EUR 100 per-overdue-day late-return fees.
- Record borrower responsibility for museum handling fees without defining the amount or formula.
- Record lost-artwork replacement and damaged-artwork restoration outcomes.
- Distinguish the borrower arrival condition report from the pre-departure report.
- Preserve existing damage-timing and conservator assessment requirements.

**Non-Goals:**
- Choose treatment of retrospective extensions for late-fee calculation.
- Define equivalence criteria for replacement artwork.
- Define handling-fee amounts or calculation rules.
- Assign uninsured restoration costs.
- Decide which museum or borrower role prepares or validates arrival reports.

## Decisions

### Record separate lifecycle outcomes
Late return, handling fee, lost artwork, and damaged artwork will have separate lifecycle records linked to the loan and artwork. The records preserve each responsibility without changing existing location or loan-history behavior.

Alternatives considered:
- One free-text incident field: rejected because late fees, replacement, and restoration need separate follow-up.
- Derive outcomes from existing damage reports only: rejected because lost and damaged outcomes have distinct remedies.

### Keep fee calculations explicit and unresolved where unspecified
Late-return fee calculation will use EUR 100 for each recorded overdue day. Handling fees will record borrower responsibility but leave amount and calculation fields unresolved.

Alternatives considered:
- Invent a handling-fee formula: rejected because no amount or formula was supplied.
- Apply a generic fee to every overdue loan: rejected because only late returns have the EUR 100 per-day rule.

### Distinguish condition reports by lifecycle stage
The pre-departure report remains owned by existing document preparation. An arrival report will be a separate record with photographs associated with the same loan. Conservator return assessment will compare the returned artwork against the pre-departure report.

Alternatives considered:
- Combine arrival and pre-departure reports: rejected because the client requires separate records.
- Assign report responsibilities now: rejected because the responsible completion and validation roles remain unresolved.

### Track restoration provider and insurer separately
Damage remediation will retain the borrower-selected provider and the borrower's insurer payment responsibility for insured restoration. Uninsured or unclear cost responsibility remains unresolved.

Alternatives considered:
- Automatically select a museum provider: rejected because the borrower selects the provider.
- Infer insurer payment for all damage: rejected because uninsured restoration costs remain unresolved.

## Risks / Trade-offs

- **Late fees overlap unresolved retrospective extensions** → Preserve extension and overdue records and defer the fee start/end rule.
- **Handling fee calculation is unknown** → Store responsibility now but leave amount and formula fields open.
- **Equivalent artwork criteria are unknown** → Record replacement is required without approving or rejecting a candidate.
- **Arrival report responsibility is unknown** → Preserve both preparation and validation fields as unresolved.
- **Uninsured restoration status is unknown** → Do not assign a payer without evidence.

## Open Questions

- How are late fees handled when a retrospective or otherwise late extension changes the agreed return date?
- What criteria determine whether replacement artwork is equivalent to lost artwork?
- What is the museum handling fee amount and how is it calculated?
- Who pays restoration costs when the borrower's insurer does not cover them or the artwork is uninsured?
- Which museum or borrower role prepares, reviews, and validates the arrival condition report with photographs?
