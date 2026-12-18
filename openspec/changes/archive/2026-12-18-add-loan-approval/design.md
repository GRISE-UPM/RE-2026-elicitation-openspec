# Design

## Context

The existing `loan-request-management` specification already defines the head of the registrar as the approver and limits loans to six months. See `proposal.md` for the added director-approval threshold.

## Goals / Non-Goals

**Goals:**
- Express the required approval authorities as independent checks.
- Make the 100000-euro and six-month boundaries deterministic.
- Preserve existing loan approval and duration behavior.

**Non-Goals:**
- Define approval workflows, notifications, or user-interface controls.
- Change the value currency or add valuation rules beyond the stated threshold.
- Alter insurance, agreement, or condition-report processes.

## Decisions

- Record both approvals on the loan independently: registrar-head approval is always required, while director approval is conditionally required.
- Compare artwork value numerically against 100000 euros. A value exactly at the threshold does not require director approval; only values greater than it do.
- Treat a missing required approval as an unapproved loan.
- Compare loan duration against six calendar months, with durations no longer than six months accepted and longer durations rejected.

Alternatives considered:
- Applying director approval to values at or above 100000 euros was rejected because the requirement says more than 100000 euros.
- Combining registrar and director approval into one final status was rejected because each authority and failure condition should remain observable.

## Risks / Trade-offs

- Artwork value may change after a valuation -> The implementation should evaluate the value recorded for the loan at approval time and avoid an invented recency rule.
- Currency conversion is not specified -> Use the recorded euro value directly; do not infer conversion behavior.
- Duration units may be ambiguous -> Calendar months are the proposed interpretation for the six-month limit, while the exact date calculation can be confirmed during implementation.

## Migration Plan

No data migration is identified. Approval rules apply to loans evaluated after this change. Existing records retain their stored approvals and durations unless revalidated.
