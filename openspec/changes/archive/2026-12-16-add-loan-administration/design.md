# Design

## Context

The existing `loan-lifecycle` capability defines core loan-record fields and the separate late-return fee. `condition-management` defines damage obligations. This change adds loan-administration behavior without changing either capability. See `proposal.md` and `specs/loan-administration/spec.md`.

## Goals / Non-Goals

**Goals:**
- Keep loan administration associated with the existing loan records rather than defining a competing record.
- Represent the stated handling-fee responsibility without assuming a fee amount or calculation.

**Non-Goals:**
- Define agreement contents, signatories, or signature steps.
- Calculate, invoice, or track handling-fee payments until clarified.
- Change the separately specified late-return fee or damage obligations.

## Decisions

- Treat agreement preparation and handling-fee responsibility as a new `loan-administration` capability. The existing `loan-lifecycle` capability remains authoritative for lifecycle record fields and late-return fees; this avoids duplicating or altering those requirements.
- Use the existing loan record when maintaining loan information. Do not introduce additional fields beyond those already specified until the proposal's open question about additional record details is answered.
- Limit the handling-fee behavior to recording that the borrower pays the museum's fee for an ordinary arrangement. Alternatives such as fee calculation, invoicing, or payment tracking are deferred because the fee amount and method are unspecified.
- Keep agreement preparation at the level stated in the specification. Do not assume agreement contents or a signature workflow.

## Risks / Trade-offs

- The handling-fee amount, calculation, and meaning of an ordinary arrangement remain unclear → Keep these details out of requirements and avoid implementing fee calculation until clarified.
- Agreement contents and signature steps remain unclear → Support preparation only as specified and defer format or workflow decisions.
- Additional loan-record fields may be needed → Reuse the current lifecycle record fields and revisit only after clarification.

## Migration Plan

No system implementation or data migration is specified by this planning change.
