# Design

## Context

Session 1 archived `loan-extensions` and `loan-requests`. This change relaxes the notice rule for extensions and adds a six-month limit on the length of a loan. See `proposal.md` for the motivation and the two delta specs under `specs/` for the required behaviour.

## Goals / Non-Goals

**Goals:**
- Late extension requests reach the committee, marked so the committee knows.
- One six-month limit applied both when a loan is requested and when it is extended.

**Non-Goals:**
- Changing the committee's decision itself or the "one extension per loan" rule.
- Rules for extension requests after the works have already come back.

## Decisions

### D1. The six months run from the start date of the loan to its return date
`loan-requests` records "the dates of the loan". The start date is the first of them and the return date the last; the length of the loan is the time between them, in calendar months, with exactly six months allowed.
*Alternative:* count from the shipment date or from the exhibition's opening. Not chosen because neither is known when the request is registered.

### D2. The three-month limit for an extension stays
The statement adds a six-month limit on the whole loan and says nothing about the existing three-month limit on an extension, so both apply. A loan of two months can be extended by at most three months, not four.
*Alternative:* the six-month limit replaces the three-month one. To confirm with the head of the registrar's office; if so, a later change removes "Maximum length of an extension".

### D3. A late extension request is marked, not rejected, also after the return date
A request received after the return date counts as late notice, like one received ten days before.

### D4. The same reason text for both six-month rejections
Both a loan request and an extension rejected for the six-month limit record "loan longer than six months", so that the history of a loan reads the same whichever step stopped it.

## Risks / Trade-offs

- [D2 may not match how the museum works] → Confirm in the next interview.
- [The Purpose of `loan-extensions` still mentions the thirty-day rule after archive] → Edit it in the main spec right after archiving (see `tasks.md`).
