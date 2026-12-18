# Proposal

## Why

Protecting artworks before departure, during transit, at the borrowing gallery, and upon return requires close coordination across the conservator, registrar's office, courier, and shipping carriers. Recording condition reports, environmental checks, damage alerts, and crating rules in one system eliminates lost paperwork and enforces physical safety policies consistently.

## What Changes

- Record pre-departure condition reports created by the conservator and return comparisons against the pre-departure report.
- Log damage incidents reported by borrowers within 24 hours and notify the conservator and registrar's office.
- Verify that the borrowing museum's gallery temperature and humidity meet required ranges prior to lending.
- Enforce selection of shipping companies exclusively from the museum's list of approved fine-art carriers.
- Require custom climate-controlled crates only for artworks valued strictly above €200,000.
- Assign a museum courier to accompany crates during transport.

## Capabilities

### New Capabilities

- `conservation-and-transport`: Condition reports, 24-hour damage reporting, gallery environmental verification, approved fine-art carriers, courier assignment, and high-value climate-controlled crating rules.

### Modified Capabilities

<!-- None -->

## Impact

- Links to loans in `loan-requests`, valuations in `loan-insurance`, and artwork status in `artwork-catalog`.
- Used directly by the conservator, registrar staff, and curators (viewing condition reports); indirectly affects borrowers, shipping companies, and couriers.
- Open item from Session 1 to confirm in Session 2: exact allowable temperature and humidity ranges for borrowing galleries, and whether courier accompaniment applies to every shipment or only crated shipments.
