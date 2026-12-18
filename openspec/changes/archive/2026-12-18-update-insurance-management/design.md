# Design

## Context

The existing `insurance-management` capability records insurance status, insured value, coverage period, and certificate submission timing. This change adds beneficiary details and checking while keeping the deadline behavior intact. See `proposal.md` and `specs/insurance-management/spec.md`.

## Goals / Non-Goals

**Goals:**
- Keep beneficiary recording and checking distinct from certificate deadline tracking.
- Make the beneficiary check informational without imposing consequences for its result.

**Non-Goals:**
- Change insurance exemption, insured-value source, coverage period, or certificate submission deadline.
- Add penalties, automatic rejection, or other insurance obligations.

## Decisions

- Represent the recorded beneficiary as information associated with the insurance certificate. This keeps it tied to the document being checked; folding it into deadline status would conflate separate concerns.
- Have the check indicate whether the recorded certificate beneficiary is Riverside Regional Museum. Do not infer rejection or other follow-up from a mismatch, since no such behavior was specified.

## Risks / Trade-offs

- Accepted name variations and the consequence of a mismatch are unspecified → Leave both unresolved in the proposal and do not encode additional matching or enforcement rules.

## Migration Plan

No system implementation or data migration is specified by this planning change.
