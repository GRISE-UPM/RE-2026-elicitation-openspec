# Design

## Context

This change extends outgoing artwork loans with condition evidence and follow-up. See `proposal.md` for scope and assumptions. The existing approved-loan lifecycle supplies loan identity, dispatch, return, and historical context.

## Goals / Non-Goals

**Goals:**
- Enforce complete pre-loan and post-return condition reports.
- Preserve report attachments and timestamps as historical evidence.
- Compare pre/post condition with conservator accountability.
- Record borrower damage notices and 24-hour timeliness.
- Automatically follow pending paperwork and reports until completion or cancellation.

**Non-Goals:**
- Selecting an image storage provider or notification transport.
- Performing automated visual damage detection.
- Replacing museum insurance or claim procedures.
- Defining which external systems deliver email, SMS, or portal alerts.

## Decisions

- Model each condition report with loan ID, report type (`pre_loan` or `post_return`), status, recorded time, author, attachment references, and completion timestamp.
- Require a completed pre-loan report before dispatch and a completed post-return report before loan closure. This uses workflow guards at server-side transition boundaries.
- Store conservator comparisons as dated records that reference both report snapshots. A comparison includes outcome, change description when applicable, and conservator identity.
- Store damage notifications with discovery timestamp, reported timestamp, artwork and loan references, reporter identity, and an on-time or late calculation.
- Calculate the 24-hour deadline from discovery timestamp plus 24 elapsed hours in the museum timezone. Preserve both timestamps in the notification record.
- Represent pending items and reminder jobs separately. A job's next-run time advances only when the item remains incomplete and not cancelled.
- Stop scheduling new reminders after completion or cancellation, but retain delivered and scheduled reminder history.
- Use append-only records for reports, comparisons, damage notices, and reminder history while maintaining a current status for workflow queries.

Alternatives considered:
- Comparing live report fields rather than snapshots was rejected because later edits could erase the evidence used for a conservator conclusion.
- One combined pre/post report was rejected because dispatch and return are separate milestones with different completion gates.
- Manual-only reminders were rejected because the requirement calls for automatic scheduling.

## Risks / Trade-offs

- [Attachment storage failures could leave incomplete reports] -> Report completion requires verified attachment persistence and a failed upload does not become complete.
- [Timezone or discovery timestamp errors could change late status] -> Store discovery, report time, and configured timezone explicitly; calculate and persist timeliness once.
- [Reminder jobs can duplicate or retry] -> Deduplicate pending-item reminder records by item and scheduled period.
- [Authorized borrowers may lack museum account access] -> Expose only borrower damage reporting, with role checks restricted to the loan's borrowing institution.
- [Reports may change after review] -> Restrict authoritative report edits after conservator comparison or mark edits as revisions that preserve the original snapshot.

## Migration Plan

For existing loans, migrate known dispatch and return facts without inferring missing report data. Mark applicable legacy reports as unknown or pending and schedule reminders only if responsible institutions and reminder configuration are available.

## Open Questions

- Which file types and maximum attachment sizes are permitted.
- What reminder intervals and recipient roles are configured for paperwork versus reports.
- Whether report revisions require conservator re-review after submission.
