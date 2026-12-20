# Design

## Context

The existing `loan-condition-reports` capability records museum-created pre-loan and post-return reports, 24-hour damage notifications, and generic pending-item reminders. The existing `collections-catalogue-integration` capability retrieves catalogue artwork records but does not define the reminder fields requested by this change. See `proposal.md` for motivation and the two delta specs for behavior.

## Goals / Non-Goals

**Goals:**
- Let an authorized borrower create an arrival condition report with photographs.
- Record the insurer responsible for damage restoration without changing 24-hour damage notification behavior.
- Schedule automatic return reminders until completion or cancellation.
- Retrieve barcode number, title, and date of creation from the collections catalogue for reminders.
- Preserve retrieved catalogue snapshots and reminder history.

**Non-Goals:**
- Replace museum-created pre-loan or post-return condition reports.
- Integrate with an external insurer or automatically pay restoration claims.
- Define reminder channels, recipient roles, or configured reminder intervals.
- Change the collections catalogue or create catalogue records.

## Decisions

- Add a distinct arrival-report record type to the condition-report model. It stores borrower identity, arrival date, report data, photograph attachments, and the associated loan. Authorization checks require the borrower role and a recorded artwork arrival.
- Keep the existing pre-loan and post-return report workflows separate from arrival reports, so museum dispatch and return review behavior remains unchanged.
- Store damage-restoration responsibility as a separate insurer record linked to the loan. The record contains insurer identity and responsibility evidence; the existing 24-hour damage notification record remains independent and retains discovery and notification timestamps.
- Model return reminders as scheduled records with a reminder date, responsible party, status, and immutable generation history. A scheduler creates reminders only while the return is outstanding and stops after completion or cancellation.
- Retrieve reminder artwork fields through the existing read-only catalogue integration. Store a snapshot of barcode number, title, and date of creation with the reminder or its source record, and retain retrieval status and timestamp.
- Use a shared reminder input object containing the loan return state and catalogue snapshot so report reminders and return reminders can share scheduling infrastructure without changing the existing generic pending-item behavior.

Alternatives considered:
- Reusing the pre-loan report type for borrower arrival reports was rejected because dispatch and arrival are distinct states and have different authors and evidence.
- Recording insurer responsibility inside damage notifications was rejected because insurer responsibility is a loan-level fact while notifications are event records.
- Pulling catalogue fields at reminder send time was rejected because source changes could make reminders inconsistent and the requirement needs a preserved snapshot.
- Adding a separate reminder scheduler for returns was rejected because it would duplicate completion/cancellation and history behavior already used by pending-item reminders.

## Risks / Trade-offs

- [A borrower could submit photographs before the artwork arrival is recorded] -> Require an arrival timestamp and reject the report before that state exists.
- [Photograph uploads can be large or fail partway] -> Store attachment metadata and completion status; publish the report only after all required attachments are stored.
- [Catalogue fields may be missing or unavailable] -> Mark the reminder as not catalogue-backed and do not create a misleading complete reminder.
- [Catalogue values can change after retrieval] -> Preserve the reminder snapshot and retrieval timestamp while indicating stale data.
- [A return can become complete or cancelled after a reminder is queued] -> Check current return status at generation and cancellation time, and preserve the queued reminder history.
- [The insurer may not be the only restoration payer] -> Store the borrower-named insurer as the responsible payer without inferring additional payers.

## Migration Plan

- Add arrival-report, insurer-responsibility, and return-reminder records without changing existing pre-loan, post-return, or damage notification records.
- Backfill existing loans with explicit unknown/pending states for arrival report and insurer responsibility rather than inferring values.
- Add catalogue reminder-field snapshot columns or records and leave existing catalogue lookup behavior unchanged.
- Keep existing pending-item reminders running; add return reminders behind the existing scheduler.
- Roll back new record types and scheduler jobs without deleting existing condition-report or catalogue history.
