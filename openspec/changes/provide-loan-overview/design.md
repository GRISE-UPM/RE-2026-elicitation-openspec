# Design

## Context

See proposal.md for the motivation and scope. The existing specifications define the loan lifecycle and scheduled return date, but the repository contains no application code, API definitions, or external-system contracts. The system's artwork catalog and the external collections catalogue are separate systems.

## Goals / Non-Goals

**Goals:**
- Keep the dashboard's loan status and due date consistent with the existing loan lifecycle.
- Check availability before accepting a request and make each status transition available to the collections catalogue.
- Let registrar staff consult accounting information without showing stale data as current.

**Non-Goals:**
- Define accounting calculations, financial field names, or changes to the loan lifecycle.
- Replace either external system or make the loan system an inventory or accounting system of record.

## Decisions

1. **Check availability synchronously during request submission and fail closed.** The system must have a valid availability result before it can accept a request; an unavailable result or an unavailable catalogue rejects submission. An asynchronous check would require a pending-request state and would change the agreed behavior.
2. **Publish lifecycle status changes from the loan system.** The loan system owns the lifecycle status defined by the existing loan-lifecycle specification. Send an update whenever that status changes, using a stable loan reference. Prefer a retryable, idempotent delivery mechanism over periodic polling so transient failures do not silently lose status updates.
3. **Exchange financial information with accounting by loan reference.** Send loan-associated financial changes to accounting and retrieve accounting information when registrar staff request it. Report retrieval failures explicitly and do not present cached data as current. Exact financial fields and identifier mappings must be agreed with the accounting system owner before implementation.
4. **Keep the dashboard list independent of accounting availability.** Build its status and due-date columns from the loan system's lifecycle records. Retrieve financial information separately on demand so an accounting outage does not prevent staff from seeing the loan overview.

## Risks / Trade-offs

- [Risk] A catalogue outage prevents request submission → Show that availability could not be validated and allow the user to retry; do not treat an unknown result as available.
- [Risk] External status delivery can fail after a local status change → Use retryable, idempotent delivery and provide a way to identify updates that remain unsynchronized.
- [Risk] Financial fields or loan references do not map cleanly between systems → Agree the mapping with both system owners and test representative records before enabling exchange.
- [Trade-off] On-demand accounting reads avoid displaying stale balances but make detail viewing dependent on accounting availability → Show an explicit unavailable state while keeping the main dashboard usable.

## Migration Plan

The project has no existing application or loan data to migrate. Implement and verify the integrations against external-system test environments before enabling them; if an integration must be rolled back, disable that exchange while retaining the loan system's local loan records and statuses.

## Open Questions

- What financial fields and loan-reference mapping does the accounting system support, and which system is authoritative for each field?
- What identifiers and interface contracts do the collections catalogue and accounting system expose, and how will integration credentials be provisioned?
