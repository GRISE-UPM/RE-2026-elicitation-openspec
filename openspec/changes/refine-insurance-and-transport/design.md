# Design

## Context

This refinement modifies `loan-transport-preparation` for approved artwork loans. Existing dispatch, exemption, certificate-deadline, and regional authorization behavior remains part of the capability.

## Goals / Non-Goals

**Goals:**
- Restrict carrier selection to the museum's approved fine-art list.
- Record separate crating and courier requirements by artwork value.
- Record loan-specific insurance policies and declared-value coverage.
- Validate the museum beneficiary, coverage period, and exclusions.
- Preserve the below-EUR-10,000 exemption and one-week post-arrival certificate deadline.

**Non-Goals:**
- Resolve who ultimately pays insurance or transportation costs.
- Resolve the partial contradiction in insurance responsibility.
- Define consequences of missing insurance certificates beyond existing follow-up behavior.
- Integrate external carrier, provider, or policy systems.

## Decisions

### Store transport preparation as loan-specific records
The transport record will hold the selected carrier, crate assignment, climate-control requirement, courier requirement, and policy reference. Each artwork in a loan will have its own crate record.

Alternatives considered:
- One shared crate field for multiple artworks: rejected because each artwork travels in its own crate.
- Infer transport requirements from a loan total: rejected because crate and courier thresholds apply to individual artwork values.

### Store individual insurance policy evidence
An insured loan will reference one policy associated with that loan. The policy record will retain borrower-declared value, insured amount, museum beneficiary status, coverage start/end milestones, and exclusions.

Alternatives considered:
- Reuse policy records across loans: rejected because each insured loan has its own policy.
- Store only a policy number: rejected because beneficiary, declared value, coverage period, and exclusions are preparation evidence.

### Preserve existing cost responsibility as unresolved
The museum-stated coverage of insurance and transportation costs will be retained as a known statement. Contradictory responsibility findings will remain open policy questions rather than selecting a payer.

Alternatives considered:
- Mark the museum as definitively responsible: rejected because responsibilities remain partially contradictory.
- Mark the borrower as responsible: rejected because that conflicts with the museum's stated cost responsibility.

## Risks / Trade-offs

- **Value threshold boundaries may be ambiguous** → Implement strictly above EUR 100,000 and EUR 200,000 for the stated triggers while retaining value for later policy review.
- **Coverage should end at back-on-display rather than a fixed date** → Store both departure and return/display milestones and calculate the coverage period from them.
- **Insurance cost responsibility is contradictory** → Record the unresolved conflict and defer cost assignment.
- **Approved carrier list is maintained outside the system** → Store and validate against a museum-maintained approved list.

## Open Questions

- Who is responsible for insurance premiums and transportation costs where the existing museum and insurance statements conflict?
- Are insurance responsibilities shared or fully borne by the museum in every insured loan?
- Does the below-EUR-10,000 exemption apply strictly below EUR 10,000, while the exact threshold at EUR 10,000 remains unresolved?
