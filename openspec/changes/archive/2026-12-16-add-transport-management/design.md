# Design

## Context

See proposal.md for the change motivation and scope. Existing specifications cover artwork, loan, and insurance information, but do not define shipment coordination or crate handling.

## Goals / Non-Goals

**Goals:**
- Represent shipment movement, museum carrier selection, individual artwork crates, crate type threshold, and crate opening on arrival.

**Non-Goals:**
- Add GPS or other unrequested location tracking.
- Define carrier ranking, recommendation, or selection algorithms.
- Add transportation rules beyond the stated carrier, crate, value-threshold, and arrival-opening requirements.

## Decisions

- Associate shipment movement records with artwork and the selected shipping company to support the requested coordination and tracking.
- Associate one crate with each artwork rather than treating a shipment as a single crate.
- Apply the custom climate-controlled crate rule as a strict value threshold: only artworks valued above 200,000 euros may use this crate type.
- Represent crate arrival and immediate opening without adding an inspection workflow or timing grace period.

## Risks / Trade-offs

- [Shipment movement details are unspecified] -> Track only movement information established by implementation needs; do not infer GPS or tracking granularity from this proposal.

## Migration Plan

No existing implementation or data migration is identified.
