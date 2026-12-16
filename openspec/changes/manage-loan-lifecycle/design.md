# Design

## Context

The approved-loan workflow begins after the existing `artwork-loans` approval behavior. This design adds a lifecycle after activation: initial duration, insurance and transport checks, one committee extension, overdue fee tracking, actual return, and permanent history. See `proposal.md` for the business scope and assumptions.

## Goals / Non-Goals

**Goals:**
- Enforce a maximum initial duration of 3 calendar months.
- Require wall-to-wall insurance and borrower-arranged transport before activation.
- Permit only one committee-approved extension of at most 3 calendar months.
- Calculate EUR 100 late fees by elapsed overdue calendar day.
- Preserve a complete historical loan record.

**Non-Goals:**
- Arranging carriers, collecting insurance premiums, or integrating with external insurers.
- Defining transport or insurance provider terms beyond the required responsibility and coverage flags.
- Waiving or discounting late fees; such behavior is not specified.
- Replacing the existing request-review and final-approval workflow.

## Decisions

- Add an approved-loan lifecycle with `scheduled`, `active`, `overdue`, `extended`, and `returned` states. `scheduled` and `active` may be represented separately or as timestamps on one loan record, but state transitions must be explicit.
- Store both `loanStartDate` and `agreedReturnDate`. Calculate the initial return date by adding at most 3 calendar months to the start date using calendar-month semantics.
- Require `wallToWallInsuranceConfirmed`, `transportArrangedByBorrower`, and activation date before a loan can become active.
- Store extensions as dated decision records with committee decision time, approved duration, original due date, new due date, and reviewer identity. A loan can accept an extension only when it has no prior extension record.
- Calculate overdue calendar days as whole museum-calendar dates strictly after `agreedReturnDate` and strictly on or before the actual return date. Multiply elapsed overdue days by EUR 100.
- For a retroactive extension, preserve the original fee history and append a committee decision that changes the current agreed return date prospectively. Do not silently erase the fact that the loan was overdue before the decision.
- Record the actual return date and finalize a snapshot of the fee through that date. Later data changes must not alter historical fee totals.
- Append lifecycle transitions and decision records to an immutable history feed; mutable operational fields hold the current state and dates.

Alternatives considered:
- Date-based prorating was rejected because the requirement defines EUR 100 per calendar day, not per hour or partial day.
- Granting extensions directly from staff was rejected because the requirement assigns extension approval to the committee.
- Replacing late-fee history after an extension was rejected because retroactive committee action must remain auditable.

## Risks / Trade-offs

- [Calendar-month edge cases vary across month lengths] -> Use the museum timezone and a tested calendar-month date function, with 31st-day behavior documented by that function.
- [Retroactive extension can make earlier overdue status ambiguous] -> Keep original due dates and the extension decision in history while updating the current agreed due date.
- [Fee totals can change when configuration or timezone changes] -> Snapshot overdue days and EUR 100/day fee at return or on each audited calculation.
- [A loan might be returned without staff noting the actual date] -> Require an actual return date for the `returned` transition and block inconsistent transitions.
- [Insurance evidence could become stale] -> Store coverage confirmation and period boundaries; do not infer continued coverage from a loan record alone.

## Migration Plan

This is a greenfield lifecycle extension. Approved loans created before lifecycle fields exist can be imported only when start date and agreed return date are known. Missing insurance or transport evidence remains explicitly unknown rather than being inferred; those loans do not become active until required evidence is supplied.

## Open Questions

- Whether insurance evidence is a boolean confirmation or a reference to external policy details.
- Whether transport is one free-text responsibility or an external carrier/booking reference.
- What exact museum timezone and month-end convention should be used for calendar calculations.
