# Proposal

## Why

The museum needs to ensure that incoming loan requests come from eligible institutions, concern lendable artwork types, and give the registrar enough time to prepare for an exhibition. Recording these rules during registration prevents unsuitable or late requests from entering the loan process.

## What Changes

- Extend loan request registration to validate the requesting institution.
- Restrict eligible artworks to paintings, sculptures, drawings, and installations.
- Require loan requests to reach the registrar at least 30 days before the exhibition opening.
- Reject or otherwise exclude requests that fail any eligibility or timing rule.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `loan-request-management`: Add eligibility and advance-notice requirements to incoming loan request registration.

## Impact

This change affects loan request registration and review rules. It introduces three validation points: borrower type, artwork type, and receipt timing relative to the exhibition opening date. Existing loan approval, duration, insurance, agreement, and condition-report behavior remains unchanged.

## Open questions (not confirmed in interview 2)
- What information does a request contain (dates, works, contact)?
- Can a request that arrives less than 30 days before the opening be accepted as an exception?