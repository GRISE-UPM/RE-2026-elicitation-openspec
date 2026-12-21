# Design

## Context

Departure is already blocked when a work has no condition report. Loans have a return date; extensions can move it. Work values come from the catalogue and are not copied. No code exists yet; these choices guide it.

## Goals / Non-Goals

**Goals:**
- Add the insurance check beside the condition report check, with no change to how departure works otherwise.
- Keep each loan's costs in one simple list.

**Non-Goals:**
- Sending fees or costs to the accounting system.
- Invoices, reminders or payment by the borrower through the system.
- Recording transport details beyond its cost.

## Decisions

- **Certificate as its own record, file as a document.** Store beneficiary, cover start, cover end and the covered works; link the file attached through `loan-documents`. Alternative: only attach the file. Rejected: the system could not check dates or beneficiary.
- **Beneficiary check by the museum's configured name.** Compare the entered beneficiary with one configured name, ignoring case and spaces. Alternative: a tick box "names the museum". Rejected: too easy to tick by mistake.
- **One costs table with a fixed payer per kind.** Each row has a kind (`handling_fee`, `insurance`, `transport`), an amount in euros and a paid date. The payer comes from the kind: borrower for the fee, museum for the rest. Alternative: a payer column. Rejected: it would allow charging the borrower for transport.

## Risks / Trade-offs

- [A work's catalogue value moves across €10,000 after a certificate is recorded] → The check uses the value at departure time.
- [The catalogue cannot be reached at departure] → Refuse the departure of works whose value cannot be read, and say why.

## Migration Plan

- New tables only; existing loans have no certificates or costs.
- Rollback: see proposal.md, Rollback Plan.
