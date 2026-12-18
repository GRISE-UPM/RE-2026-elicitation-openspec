# Proposal

## Why

The registrar's office currently manages artwork loan information with paper files and spreadsheets, making basic tracking slow and error-prone. Establishing a structured artwork catalog with basic identifying details is Elena's first priority before expanding to full loan workflows prior to next March.

## What Changes

- Introduce basic artwork records storing title, artist, barcode number, and current display/loan status.
- Synchronize artwork records with the museum's existing collections catalogue.
- Support barcode scanner lookup and barcode label printing using the office's existing barcode hardware.
- Track the mandatory 48-hour rest period after an artwork returns from a loan before it goes back on display.

## Capabilities

### New Capabilities

- `artwork-catalog`: Core artwork metadata records, collections catalogue synchronization, barcode hardware integration, and post-return rest period status tracking.

### Modified Capabilities

<!-- None (greenfield project) -->

## Impact

- Establishes the foundational artwork data domain used by all subsequent loan management capabilities.
- Integrates with the existing museum collections catalogue and office barcode scanner and printer.
- Affects registrar staff, curators, the conservator, and museum visitors indirectly through display availability tracking.
- Out of scope for this change: loan requests, approvals, insurance, conservation reports, and user permissions (specified in dedicated capabilities).
- Target delivery: before next March while the museum's loan programme is closed.
