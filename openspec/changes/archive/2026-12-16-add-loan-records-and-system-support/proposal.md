# Proposal

## Why

Loan information is spread across records and supporting documents, making it harder for staff to retrieve a complete history, prepare reports, and coordinate work across museum systems. A shared, accessible record with controlled access and easier review of dates and insurance information can improve information availability and help reduce errors.

## What Changes

- Maintain a history for every artwork loan and allow staff to attach and retrieve agreements, condition reports, shipment details, and return information.
- Support preparation of reports from loan information.
- Restrict system access to registrar's office staff, curators, the conservator, and the director, while supporting simultaneous access by multiple users.
- Provide usable access to loan information and coordinate loan work with the collections catalogue, accounting system, email, and calendar.
- Support staff review of loan dates and insurance information to help prevent errors.

## Capabilities

### New Capabilities

- `loan-records`: Historical loan records, associated documents, retrieval, reporting, and review of dates and insurance information.
- `loan-access`: Access to the loan system for the specified staff roles and simultaneous use by multiple users.
- `loan-integrations`: Coordination of loan work with the collections catalogue, accounting system, email, and calendar.

### Modified Capabilities

None. The existing loan request and loan lifecycle changes are in flight, and there are no archived specs to modify.

## Impact

This adds requirements for record keeping, access, and system coordination. The repository has no implementation, interfaces, or connected-system details. The specific data exchanged with external systems, role-specific permissions, concurrent editing behavior, report formats, and measurable usability criteria remain to be elicited.

## Open Questions

- For each connected system, what information and actions must be coordinated, in which direction, and through which supported interface?
- What actions may each staff role perform, and how are role memberships maintained?
- Can multiple users edit the same loan at once, and what should happen when their edits conflict?
- Which reports are needed, who prepares them, and what formats and information must they contain?
- What date and insurance comparisons should the system perform, and should inconsistencies be presented for review, warned about, or prevented?
- Which common tasks define an easy-to-use system, and how will usability be assessed?
- Are existing loan records or documents to be imported?
