# Design

## Context

See proposal.md for motivation and scope. The repository has artwork, borrower, loan request, and loan lifecycle specifications, but no insurance implementation.

## Goals / Non-Goals

**Goals:**
- Represent artwork insurance tracking and certificates.
- Represent the 10,000-euro uninsured threshold.
- Represent borrower-supplied insured values.
- Represent coverage from gallery departure until return to museum display.
- Represent certificate submission within one week after arrival.

**Non-Goals:**
- Add penalties for missing or late certificates.
- Add certificate format, document type, or other certificate requirements.
- Add insurance rules not stated in the proposal.

## Decisions

- Store insurance status, insured value, coverage start, coverage end, and certificate submission information.
- Treat artwork value below 10,000 euros as eligible to travel without insurance.
- Apply only the stated threshold rule and leave behavior at exactly 10,000 euros unchanged until separately specified.
- Calculate certificate timing relative to artwork arrival and one week after arrival.

## Risks / Trade-offs

- [Threshold boundary behavior] -> Preserve the value below 10,000 euros rule exactly and do not add an invented rule for the boundary.

## Migration Plan

No existing implementation or data migration is identified.
