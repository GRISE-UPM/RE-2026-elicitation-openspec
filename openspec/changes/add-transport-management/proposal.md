
# Proposal

## Why

The Riverside Regional Museum's registrar needs to coordinate artwork shipments and track artwork movements while respecting the museum's carrier selection, packaging, and arrival procedures.

## What Changes

- Support shipment coordination and recording artwork movements.
- Allow the registrar to consult recorded artwork movements.
- Restrict shipping company selection to the museum's approved fine-art carriers.
- Require a separate crate assignment for each transported artwork.
- Restrict eligibility for custom climate-controlled crates to artworks valued strictly above 200,000 euros.
- Support recording crate arrival and opening events in accordance with the immediate opening rule.

## Capabilities

### New Capabilities

- `transport-management`: Coordinate artwork shipments and maintain records of artwork movements, carrier assignments, individual crates, and arrival handling.

### Modified Capabilities

- None.

## Open Questions

- Who is responsible for maintaining the approved carrier list?
- Who pays for transportation and packaging?
- Must every artwork valued above 200,000 euros travel in a custom climate-controlled crate?
- Which artwork value is used to determine crate eligibility?
- Are the same packaging rules applied to outbound and return shipments?
- Who is responsible for recording artwork departures and arrivals?
- Who is responsible for opening crates upon arrival?
- What constitutes immediate opening, and are exceptions permitted?
- What information must be recorded for each artwork movement?

## Impact

- Adds the `transport-management` OpenSpec capability and its requirements.
- Relates to artwork-management, loan-lifecycle, insurance-management, and condition-management.
- No implementation code or external systems are affected by this specification change.
