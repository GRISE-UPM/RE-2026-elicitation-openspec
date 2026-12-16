# Design

## Context

See proposal.md for motivation and scope. Existing repository specs cover artwork, borrower, and loan request behavior; this change adds the lifecycle of an approved loan.

## Goals / Non-Goals

**Goals:**
- Represent the stated loan record fields and lifecycle status.
- Represent the six-month initial duration, single three-month extension, committee approval, retrospective submission, and daily late fee.
- Preserve unresolved duration-combination and retrospective-fee decisions.

**Non-Goals:**
- Invent status-code values or status transition sequences.
- Decide whether the six-month limit applies before or after the extension.
- Decide whether approved retrospective extensions remove, reduce, or preserve previously accumulated late fees.

## Decisions

- Model a loan as start date, return date, borrower, artwork barcode, condition report, status, and extension state.
- Keep status codes intentionally unspecified rather than defining example or implementation values.
- Represent the initial duration as at most six months.
- Represent one extension with a maximum of three months and committee approval.
- Allow an extension request independent of whether the return date has passed.
- Calculate or present 100 euros per late day only for the stated late-return fee.

## Risks / Trade-offs

- [Maximum total duration is unresolved] -> Store initial and extension durations separately and do not enforce a combined total.
- [Retrospective extension fee effect is unresolved] -> Do not invent retroactive fee adjustments; record the ambiguity for later clarification.

## Open Questions

- Does a three-month extension raise the maximum total duration above six months, or is the six-month maximum intended to cover the combined loan?
- When an extension is requested after the return date and approved, should prior late fees remain, be recalculated, or be removed?

## Migration Plan

No existing implementation or data migration is identified.
