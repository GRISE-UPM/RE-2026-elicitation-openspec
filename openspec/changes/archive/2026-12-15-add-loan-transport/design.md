# Design

## Context

Greenfield: the repository holds no code yet. The `loan-requests` design (archived change `2026-12-15-add-loan-requests`) sets out the domain core: a loan request lists works by inventory number and has a status (`pending`, `approved`, `refused`), and rules are separate named checks that run before anything is recorded. `loan-insurance` records the declared value of each work on a loan. `condition-reports` adds the movement record of each work on a loan (`left at`, `back at`) and guards "record departure" with the departure-report check. This change adds carriers, crates and couriers, and a second guard on departure. The behaviour to build is in `specs/loan-transport/spec.md`; motivation, assumptions and open points are in proposal.md.

## Goals / Non-Goals

**Goals:**
- Carrier, crate and courier follow the check-then-record pattern of the other capabilities.
- "Needs a courier" is computed from the declared value, not stored, so it follows any change to the declared value.
- The one-hundred-thousand-euro threshold is a named constant next to the other limits.
- Departure guards are composable: the courier check joins the departure-report check without either knowing about the other.
- Acceptance tests mirror the spec scenarios one to one.

**Non-Goals:**
- How a carrier gets approved, carrier contracts, prices, bookings or transport dates (proposal.md - Open Questions 1 and 7).
- Crate construction, climate requirements or crate reuse across loans (Open Question 3).
- Couriers' travel arrangements and costs (Open Question 6).
- Restricting actions to the registrar's office by role, user interface, notifications and authentication, as for the other capabilities.

## Decisions

### Approved carriers are a museum-wide list; a loan refers to one carrier
The list holds carriers by name. A loan gets one optional `carrier` reference, checked against the list when it is chosen. Removing a carrier from the list does not clear it from loans that already chose it; whether it should is Open Question 1.
- *Alternative*: a carrier per work. Rejected: Elena spoke of "the carrier of each loan". Moving the reference to the work later is local if Open Question 2 says otherwise.

### A crate is an identifier on the work of a loan, unique within the loan
Each work on a loan gets an optional `crate` identifier. Recording a crate checks that no other work on the same loan uses that identifier. Uniqueness is scoped to the loan because the same crate may be reused for a later loan (Open Question 3); widening the check to all loans in progress is a one-line change.
- *Alternative*: a crate entity with contents. Rejected for now: no crate attributes were stated, and "one work per crate" is fully expressed by the uniqueness check.

### Courier is named per work and must belong to the registrar's office
Each work on a loan gets an optional `courier` (a staff member). Naming a courier checks that the person belongs to the registrar's office. A courier can be named for any work, including one below the threshold; only above it is a courier required. One person can be named for several works of the same loan.
- Staff membership needs only a minimal staff record (name, department). It is not authentication.

### Departure has a list of guards
"Record departure" runs a list of departure checks. `condition-reports` contributes "departure report on file"; this change adds "courier named when declared value > 100,000 euros". A work without a declared value is treated as not needing a courier, matching the proposal's assumption; this is the one place to change if Open Question 5 says otherwise.
- *Alternative*: putting the courier check inside the existing departure operation. Rejected: each capability's rule stays in its own module and test file.

## Risks / Trade-offs

- [A work with no declared value leaves without a courier even if it is very valuable (Open Question 5)] → The rule reads the declared value in one place. Requiring a declared value before departure, or using another valuation, is local to the courier guard.
- [Carrier and crates are not required before departure, so a work could leave with neither recorded (Open Question 3)] → Adding them as departure guards uses the same guard list, without changing the model.
- [Removing a carrier from the list leaves loans pointing at it] → Accepted until Open Question 1 is answered. A lookup can flag loans whose carrier is no longer approved.
- [Anyone can choose carriers or name couriers while roles are not modelled] → Accepted as for the other capabilities. A role guard can be added when authentication arrives.
