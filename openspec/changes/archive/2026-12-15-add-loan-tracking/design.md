# Design

## Context

Greenfield: the repository holds no code yet. The earlier designs set out the domain core. A loan request (`add-loan-requests`) lists works by inventory number and has a borrower, a status (`pending`, `approved`, `refused`) and a return date. An approved extension (`add-loan-extensions`) replaces that return date. `add-condition-reports` gives each work of an approved loan a movement record with `left at` and `back at`. `loan-insurance` counts its certificate deadline from the date a work arrives at the borrower, but no design adds that date to the movement record. This change is almost entirely read-only: it derives whereabouts, availability, a borrower's view and reminders from data that is already recorded. The behaviour to build is in `specs/loan-tracking/spec.md`. Motivation, assumptions and open questions are in proposal.md.

## Goals / Non-Goals

**Goals:**
- Whereabouts and availability are computed from the movement record on demand. They are never stored, so they cannot fall out of step with it.
- "Today" is an input to every date-dependent rule, so the reminder scenarios can be tested with a fixed date.
- Acceptance tests mirror the spec scenarios one to one.

**Non-Goals:**
- Places other than the museum, the journey out and the borrower, such as the journey back, storage or a touring exhibition's venues (proposal.md - Open Question 1).
- Checking requested works against availability when a loan request is submitted (Open Question 3).
- How a reminder reaches people (email, messages in the system). This design produces the list of reminders due on a date. Delivering them is a separate adapter (Open Question 6).
- Showing the borrower anything beyond status and return date (Open Question 5).
- Authentication and role checks, as for the other capabilities. The borrower's view is filtered by the borrower identity it is given.

## Decisions

### Add `arrived at` to the movement record
The movement record gets a third timestamp, `arrived at`, between `left at` and `back at`, with a "record arrival" operation that requires the work to have left and not to be back yet. `loan-insurance` already needs this date. If its implementation has already added the date, this step reuses it.
- *Alternative*: treat a work as "at the borrower" as soon as it leaves. Rejected: the spec distinguishes "in transit to the borrower", and the insurance deadline already depends on arrival.

### Whereabouts is a function of the movement record
`whereabouts(work)` finds the work's movement record on an approved loan that has `left at` set and `back at` empty. A work can be away for only one loan at a time. With no such record, the result is "in the museum". With `arrived at` empty, it is "in transit to the borrower". Otherwise it is "at the borrower", together with the borrower and the loan's current return date. Availability is "on loan" exactly when such a record exists, and "available" otherwise. Both lookups share the same query.
- *Alternative*: a stored status field on the work, updated by each movement operation. Rejected: it duplicates the movement record and every new movement (for example, the journey back in Open Question 1) would need to keep it in sync.

### Current return date is one function
`current return date(loan)` returns the new return date of an approved extension if there is one, and otherwise the request's return date. Whereabouts, the borrower's view and the reminders all use it, so an approved extension is reflected everywhere in the same way.

### Borrower's view is a query filtered by borrower
"My loans" returns the borrower's loan requests with their status and current return date. Requests of other borrowers are excluded by the query itself, not by the user interface.

### Reminders are computed for a given date and given once
`reminders due(today)` returns each approved loan whose current return date is exactly thirty calendar days after `today`. A reminder log records (loan, return date) pairs that have been given, so running the job twice on the same day does not repeat a reminder. Because the key includes the return date, an approved extension produces a new reminder for the new date. A daily job calls `reminders due` and hands the result to the delivery adapter.
- *Alternative*: schedule a reminder when a loan is approved and reschedule it when an extension is approved. Rejected: it spreads the rule across the approval operations and loses reminders if scheduling fails. Computing them from "today" keeps the rule in one place and makes it easy to test.
- The thirty-day offset is a named constant next to the other limits.

## Risks / Trade-offs

- [If the daily job does not run on the exact day, that reminder is missed] → `reminders due` can be widened to "return date within thirty days and not yet reminded". The log prevents duplicates. Start with the exact-day rule from the spec, and widen it if Elena confirms (Open Questions 6 and 8).
- [A work is shown "at the borrower" during the journey back, because that journey is not recorded] → Accepted until Open Question 1 is answered. Adding a `left borrower at` timestamp only adds a branch to the whereabouts function.
- [A work promised to an approved loan but not yet gone is shown as available] → Matches the proposal's assumption. Changing the definition is local to the availability query (Open Question 3).
- [Anyone can see any work's whereabouts or any borrower's loans while roles are not modelled] → Accepted as for the other capabilities. A role guard can be added when authentication arrives.
