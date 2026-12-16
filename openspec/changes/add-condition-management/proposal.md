
# Proposal

## Why

The Riverside Regional Museum needs a consistent way to document artwork condition before departure and upon return, manage damage incidents, record restoration responsibilities, and track the mandatory rest period before returned artworks are displayed again.

## What Changes

- Enable the conservator to record pre-departure condition reports.
- Support comparison of returned artwork condition with the initial condition report.
- Record damage notifications received from borrowers, who must report damage within 24 hours.
- Track the museum's obligation to inform borrowers of damage or condition changes discovered upon return within 24 hours.
- Record the restoration provider selected by the borrower.
- Record the borrower's insurer as responsible for restoration costs for insured damaged artworks.
- Track the mandatory 48-hour rest period before returned artworks are displayed again.

## Capabilities

### New Capabilities

- `condition-management`: Maintain artwork condition reports, support return inspections, track damage notifications and restoration responsibilities, and monitor the mandatory rest period after return.

### Modified Capabilities

- None.

## Open Questions

- Does the borrower's 24-hour damage reporting deadline begin when the damage occurs or when the borrower discovers it?
- What information must a condition report contain?
- Are photographs or other supporting documents required in condition reports?
- Who is responsible for informing the borrower of damage discovered upon return?
- What happens if either party fails to report damage within 24 hours?
- Who pays for restoration when an uninsured artwork is damaged?
- Does the museum need to approve the restoration provider selected by the borrower?
- Does the 48-hour rest period also apply before an artwork can be shipped to another institution?

## Impact

- Adds the `condition-management` OpenSpec capability and its requirements.
- Relates to artwork-management, loan-lifecycle, insurance-management, and transport-management.
- No existing requirements are modified.
- No implementation code or external systems are affected by this specification change.
