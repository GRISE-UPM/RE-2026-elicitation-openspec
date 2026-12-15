# Proposal

## Why

Loan decisions need a reliable record of the artworks the museum can lend. Elena specified the identifying and descriptive information to keep, and said an artwork must already be in the system before a loan is approved.

## What Changes

- Add an artwork catalog that stores each artwork's barcode number, title, artist's name, creation date, and medium.
- Require the artwork to be present in the catalog before its loan can be approved.

## Capabilities

### New Capabilities
- `artwork-catalog`: Maintain artwork records and ensure loan approval is limited to cataloged artworks.

### Modified Capabilities

## Impact

- Adds a new artwork-catalog capability; the repository currently has no existing capability specs or application code.
- Affects loan approval eligibility by requiring a corresponding catalog record. No external API or system integration was identified for this change.
