# Proposal

## Why

The second client interview adds a borrower-provided facility report demonstrating climate control and security in the exhibition rooms. The loan-request capability needs to support recording this report without changing the existing request, review, approval, authorisation, or overlap behavior.

## What Changes

- Add support for recording a borrower's facility report about climate control and security in its exhibition rooms.
- Preserve all existing loan-request submission, review, approval, regional authorisation, and overlapping-request requirements.
- Do not define environmental thresholds, security standards, report deadlines, or automatic approval criteria.

## Capabilities

### New Capabilities

### Modified Capabilities
- `loan-request-management`: Add support for recording a borrower-provided facility report.

## Open Questions

- What information or evidence must the facility report contain to demonstrate climate control and security?
- Is the report required at a particular stage of the loan-request process, and if so, when?
- How does the registrar assess the report, and does that assessment affect request review or approval?
- Are there specific environmental thresholds or security standards? None were established in the interview.
- How should the report be associated with the borrower, exhibition, or loan request if an institution has multiple exhibition rooms or requests?

## Impact

- Updates the existing `loan-request-management` capability only.
- Existing submission deadlines, review handling, head-of-registrar approval, regional authorisation checks, and overlapping-request handling remain unchanged.
