# Design

## Context

Departures are recorded per work (`loan-condition`), returns per work (`loan-returns`), and each loan has a return date that extensions can move. Work names come from the catalogue and are not copied. No code exists yet; these choices guide it.

## Goals / Non-Goals

**Goals:**
- Build the history, the page and the reports from records that already exist.

**Non-Goals:**
- Filtering, sorting, searching or exporting the page.
- Reports by period, borrower or work.
- Notices to borrowers about overdue works.

## Decisions

- **No new history table.** The history is a read query over loans, departures and returns. Alternative: copy each event into a history table. Rejected: it duplicates data and adds code; the existing records are never deleted.
- **Forbid deleting loans, departures and returns.** The API offers no delete for them. That is what keeps the history.
- **Work names read from the catalogue when the page loads.** As `catalogue-integration` requires. Fetch names in one batch per page, not one call per line.
- **Reports as SQL counts over the same query.** Out: departed and not returned. Overdue: out and current return date before today. Returned: has a return record. Alternative: keep running totals. Rejected: they can drift from the records.
- **"Today" in the museum's time zone.** So a work due on 1 June becomes overdue at the start of 2 June locally.

## Risks / Trade-offs

- [The page grows long over the years] → Page it in the API; filters can come later.
- [The catalogue is slow or down] → Show the work's catalogue number when its name cannot be read.

## Migration Plan

- No data migration; the page and reports read existing records.
- Rollback: see proposal.md, Rollback Plan.
