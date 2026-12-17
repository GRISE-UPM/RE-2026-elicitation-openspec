# Proposal

## Why

Support transport arrangements according to the elicited artwork value thresholds.

## What Changes

The system must support the organization of artwork transport. Artworks worth more than 100,000 euros require a courier from the museum. Artworks worth less than 100,000 euros use a shipping company selected from the museum's approved fine-art carriers. Artworks worth more than 200,000 euros require custom crates with climate control.

## Capabilities

### New Capabilities

- `transport-management`: Support transport arrangements according to the elicited artwork value thresholds.

### Modified Capabilities

None.

## Impact

This greenfield change specifies business behavior for the museum loan system.

## Open Questions

- What transport arrangements apply at exactly 100,000 euros?
- For artworks over 100,000 euros, how does the museum courier relate to a shipping company and the approved carrier list?
- The interview assistant flagged the 200,000-euro crate threshold as potentially inconsistent with the courier threshold. Elena reaffirmed 200,000 euros; does that distinction reflect the intended policy?

The strict thresholds reflect the current elicited rules. A courier is not assumed to replace a shipping company.
