# Proposal

## Why

Once an artwork loan is approved, staff need to coordinate its agreement, insurance, condition, transport, location, and return across multiple stages. A managed lifecycle will help ensure the stated loan limits and handling rules are followed and provide a record of the artwork through its return.

## What Changes

- Add lifecycle management for approved artwork loans, including loan agreements, insurance assessments, condition reports, shipment coordination, location tracking, and returns.
- Enforce a maximum loan duration of six months and allow one extension of up to three months with committee approval.
- Ensure insurance covers the artwork from departure until its return to the gallery.
- Restrict shipping company selection to the museum's approved fine-art carriers.
- Require custom climate-controlled crates for artworks valued above EUR 200,000.
- Support the conservator comparing the returned artwork's condition with its pre-departure condition report.
- Record borrower damage reports against the stated 24-hour reporting requirement and assess a late-return fee of EUR 100 per day.

## Capabilities

### New Capabilities

- `loan-lifecycle`: Management of approved artwork loans from agreement through transport and return.

### Modified Capabilities

None. The existing in-flight `loan-requests` proposal covers incoming requests and their approval; this capability begins with an approved loan.

## Impact

This adds a new requirements capability. The repository has no implementation, APIs, or dependencies to extend. The timing basis for the damage-reporting window and late-return fee, and the detailed agreement, insurance, and shipment workflows, remain to be confirmed.

## Open Questions

- Does the six-month maximum loan duration include an approved extension, or does it apply before the extension?
- Is there a deadline for requesting an extension? Elena's answers were uncertain or contradictory; no extension request deadline is specified as a system rule here.
- Who approves the loan itself, separate from the confirmed committee approval required for an extension?
- What event starts the borrower's 24-hour damage-reporting period?
- What transport or packaging requirements apply to artworks valued at or below EUR 200,000?
- How are late-fee days counted, including partial days and the applicable time zone?
- What information and evidence must the agreement, insurance assessment, shipment record, and return record contain?
