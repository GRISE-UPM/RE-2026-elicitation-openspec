# Design

## Context

Loan shipping currently has no shipping-specific requirement in `loan-request-management/spec.md`. See `proposal.md` for the approved-carrier and high-value transport rules.

## Goals / Non-Goals

**Goals:**
- Validate carrier membership before shipment planning is completed.
- Apply the 200000-euro custom-crate and climate-control thresholds consistently.
- Keep shipping requirements observable and independent of insurer or carrier implementation details.

**Non-Goals:**
- Maintain or publish the museum's approved carrier list.
- Define carrier contracts, routes, schedules, or service levels.
- Specify temperature and humidity targets for climate control.

## Decisions

- Store carrier eligibility as membership in the museum's approved fine-art carrier list. Shipping is blocked unless the selected carrier is a member.
- Compare artwork value numerically in euros. Enhanced requirements apply only when value is greater than 200000 euros; exactly 200000 euros does not trigger them.
- Record custom-crate and climate-control status independently so missing or false conditions remain visible.
- Apply enhanced transport requirements to outbound and return journeys as part of the complete loan shipment.

Alternatives considered:
- Using a threshold of at least 200000 euros was rejected because the requirement says more than 200000 euros.
- Combining crate and climate-control checks into one transport state was rejected because the two requirements can fail independently.

## Risks / Trade-offs

- The approved carrier list may change -> The implementation should reference the current controlled list rather than hardcoding carriers.
- Artwork value may be missing or stale -> Require a confirmed euro value before applying the high-value threshold.
- Climate-control capability may vary by carrier or route -> Record climate control explicitly as a shipment requirement and verification state.

## Migration Plan

No data migration is identified. Shipping rules apply to newly arranged shipments and existing shipments when resubmitted for planning.
