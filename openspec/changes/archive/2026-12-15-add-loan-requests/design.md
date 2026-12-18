# Design

## Context

See `proposal.md` for motivation and scope. Elena highlighted date mistakes and slow response times under paper/spreadsheet workflows, and confirmed in Session 1 that reviewing a request takes roughly 60 days while loans last at most 6 months with one committee-approved extension up to 3 months.

## Goals / Non-Goals

**Goals:**
- Model loan lifecycles as an explicit state machine (`requested` → `under_review` → `approved` / `rejected` → `active` → `extended` → `returned`) with append-only event history.
- Keep date-rule thresholds (advance notice, review window, max duration, extension cap) configurable via domain policy settings so Session 2 clarifications do not require structural rework.
- Integrate with museum email and calendar via asynchronous adapters so external mail/calendar outages do not block loan recording.

**Non-Goals:**
- Implementing insurance verification, condition reports, transport logistics, or heritage authorisations (handled in dedicated capabilities).

## Decisions

- **Append-only audit log for loan history:** Store every state transition and decision as an immutable event linked to both loan and artwork identifiers. *Alternative considered:* Overwriting current status fields only, rejected because it cannot provide the clear history Elena requested.
- **Configurable policy constants:** Centralize temporal limits (90-day advance notice, 60-day review target, 6-month duration, 30-day extension notice, 3-month max extension). *Alternative considered:* Hard-coding dates across UI and validation logic, rejected because several rules still require Session 2 confirmation.
- **Calendar sync via event identifiers:** Persist external calendar event IDs per milestone so extension updates modify existing entries cleanly rather than creating duplicates.

## Risks / Trade-offs

- **Session 1 conflicting statements** → Elena mentioned both 30 days and 90 days for advance notice, both head of registrar's office and director for approval, both 30 days before return and post-return requests for extensions, and the assistant flagged 6-month limits for travelling exhibitions. All four points are flagged for Session 2 clarification and subsequent `MODIFIED` deltas if needed.
- **Email/calendar provider unavailable** → Queue sync jobs and surface sync status without blocking core loan creation.
