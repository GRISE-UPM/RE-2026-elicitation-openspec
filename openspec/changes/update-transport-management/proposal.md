# Proposal

## Why

The second client interview establishes that artworks valued strictly above 100,000 euros must be accompanied during transportation by a courier from the museum. The transport-management capability needs to support recording the assigned museum courier.

## What Changes

- Add the requirement for artworks valued strictly above 100,000 euros to be accompanied during transportation by a museum courier.
- Support recording the assigned museum courier.
- Keep this courier threshold distinct from the existing 200,000-euro threshold for custom climate-controlled crates.
- Preserve existing carrier selection, crate assignment, movement tracking, and arrival requirements.
- Do not add courier responsibilities, costs, or exceptions.

## Capabilities

### New Capabilities

### Modified Capabilities
- `transport-management`: Add museum courier accompaniment and assignment recording for artworks valued strictly above 100,000 euros.

## Open Questions

- What information about the assigned museum courier must the system record?
- Who assigns the courier, and are there requirements about courier qualifications or availability?
- Does the courier accompany the artwork for the entire transportation or only particular segments?
- Are there any exceptions to the accompaniment requirement?
- Are there costs associated with courier accompaniment, and who is responsible for them?

## Impact

- Updates the existing `transport-management` capability only.
- Adds a courier accompaniment threshold of strictly above 100,000 euros, separate from the existing strictly-above-200,000-euro custom climate-controlled crate threshold.
- Existing carrier, crate, movement, and arrival requirements remain unchanged.
