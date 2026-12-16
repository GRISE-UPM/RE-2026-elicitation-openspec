# Design

## Context

The existing loan-lifecycle specification includes a condition report in each loan record. The new condition-management capability adds pre-departure recording and return comparison without changing the existing loan-lifecycle requirements. See `proposal.md` and `specs/condition-management/spec.md` for the motivation and behavior contract.

## Goals / Non-Goals

**Goals:**
- Keep the initial condition report available as the comparison baseline for the returned artwork.
- Keep return observations and related condition-management behavior associated with the relevant loan.

**Non-Goals:**
- Define automatic borrower or museum notifications.
- Define restoration-provider selection criteria or payment procedures beyond the stated borrower choice and insurer responsibility.
- Apply the 48-hour rest requirement to subsequent shipments.

## Decisions

- Use the loan's initial condition report as the comparison baseline. This aligns with the condition report already required on a loan record; creating a separate baseline would duplicate that information.
- Keep return condition comparison within the new condition-management capability rather than modifying the existing loan-lifecycle requirements. This preserves existing behavior while adding the requested process.
- Treat the 48-hour rest period as applying after an artwork's return, not as a general rule for subsequent shipments. No shipment-related rest rule is specified.
- Do not assume the system sends notifications automatically. The requirements state who must inform whom and by when, but do not prescribe a communication channel or automation.

## Risks / Trade-offs

- The start event for the borrower's 24-hour damage-reporting period is unspecified. Leaving it unresolved avoids choosing between damage occurrence and borrower discovery; this limits precise deadline validation until clarified.
- The requirements do not specify a notification channel. The design therefore does not prescribe one.

## Migration Plan

No system implementation or data migration is specified by this planning change.

## Open Questions

- For Session 2: Does the borrower's 24-hour period to report damage start when the damage occurs or when the borrower discovers it?
