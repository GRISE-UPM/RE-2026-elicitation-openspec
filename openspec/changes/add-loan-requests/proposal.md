# Proposal

## Why

Loans are handled today with paper files, spreadsheets and emails. The registrar's office loses track of the paperwork and takes too long to answer requests.

## What Changes

- Register each request with the work's title, the artist and the requesting institution.
- Accept requests only from museums, foundations and public institutions.
- Check that requests arrive at least 30 days before the opening, and leave late ones to the head of the registrar's office.
- Keep the information and documents of a loan together in one record.

## Capabilities

### New Capabilities

- `loan-requests`: registration of loan requests, who may borrow, the notice period and the single record of each loan

### Modified Capabilities

None.

## Impact

New system; there is no existing code or specification.

## Open Questions

- What other data must a request include? The opening date is assumed, because the 30-day rule cannot be checked without it.
- What happens to a request that arrives late? Elena did not say. It is assumed that she decides, instead of the system refusing it.
- How does the office check that an institution is legitimate?
