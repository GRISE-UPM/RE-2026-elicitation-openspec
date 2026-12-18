# Design

## Context

See `proposal.md` for motivation and scope. Elena confirmed in Session 1 that the conservator performs both pre-departure and return condition inspections, borrowers must report damage within 24 hours, gallery temperature and humidity must stay within required ranges, carriers must come from the approved fine-art carrier list, a courier accompanies crates, and custom climate-controlled crates apply only to works worth over €200,000.

## Goals / Non-Goals

**Goals:**
- Gate loan dispatch on verifiable physical-safety preconditions: pre-departure condition report, compliant gallery climate check, approved carrier, courier assignment, and (if >€200,000) climate-controlled crate confirmation.
- Preserve immutable pre-departure reports so return comparisons are auditable and viewable by curators.
- Keep environmental target ranges and the €200,000 crating threshold configurable so exact temperature/humidity bounds confirmed in Session 2 can be plugged in cleanly.

**Non-Goals:**
- Real-time IoT sensor streaming from crates or borrowing galleries (manual/document-verified facility readings are in scope for Session 1).

## Decisions

- **Immutable condition report snapshots:** Once submitted by the conservator, pre-departure condition reports are locked read-only; return inspections link directly to the departure report ID for side-by-side comparison. *Alternative considered:* Editing a single mutable condition document, rejected because it destroys baseline evidence if damage occurs.
- **Dedicated approved-carrier registry:** Store approved fine-art carriers in a managed reference list referenced by ID on shipments. *Alternative considered:* Free-text carrier names, rejected because typos and unapproved vendors could bypass policy.
- **Configurable climate bounds:** Store min/max temperature and relative humidity bounds in museum policy settings (to be populated with exact figures once Elena specifies them in Session 2).

## Risks / Trade-offs

- **Exact temperature/humidity ranges not yet specified by Elena** → Parameterize range thresholds and confirm exact numeric limits (and whether they vary by medium) in Session 2.
- **Courier scheduling conflicts across simultaneous loans** → Flag overlapping courier transport dates during assignment.
