# Design

## Context

See `proposal.md` for motivation and scope. Elena confirmed three specific institutional rules in Session 1: the borrower declares the insured value, coverage runs nail-to-nail (gallery departure until back on the museum wall), the certificate naming the museum as beneficiary arrives within 7 days after artwork arrival, and works under €10,000 may travel uninsured.

## Goals / Non-Goals

**Goals:**
- Represent insurance compliance as an explicit checklist per loan (`valuation`, `coverage_dates`, `beneficiary`, `certificate_received`) with automated deadline tracking.
- Decouple accounting synchronization behind an integration adapter with retryable delivery.

**Non-Goals:**
- Issuing insurance policies directly or integrating with external insurer portals (insurers are indirect stakeholders).

## Decisions

- **Separate insurance compliance record per loan:** Attach an insurance sub-record storing declared value (in integer euro cents), exemption status, policy start/end dates, beneficiary confirmation, certificate attachment metadata, and arrival+7-day deadline. *Alternative considered:* Storing flat fields on the loan entity, rejected because extensions can require updated certificates and policy periods.
- **Explicit threshold constant (€10,000):** Store the low-value exemption threshold as a configurable policy value so it can be removed or adjusted in Session 2 if Elena clarifies the nail-to-nail vs. <€10,000 warning.
- **Outbox-style accounting sync:** Queue accounting updates asynchronously so accounting maintenance windows never block registrar operations.

## Risks / Trade-offs

- **Session 1 Assistant Warning on <€10,000 exemption** → The assistant warned that travelling without insurance seems inconsistent with nail-to-nail coverage; Elena repeated the <€10,000 rule in Session 1, so we capture it now and flag it for explicit confirmation in Session 2.
- **Loan extensions changing return dates** → Extending a loan must trigger re-verification of nail-to-nail end dates against the new return date.
