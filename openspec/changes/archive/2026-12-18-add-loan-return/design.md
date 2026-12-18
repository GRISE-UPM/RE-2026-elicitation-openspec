# Design

## Context

The loan closeout process currently has no return-inspection or incident-handling requirements. See `proposal.md` for the borrowing return obligations.

## Goals / Non-Goals

**Goals:**
- Record return condition comparison outcomes.
- Track damage reporting, restoration responsibility, loss replacement, and late fees.
- Make incident responsibilities observable and testable.

**Non-Goals:**
- Define restoration providers or insurer contracts.
- Define what makes one artwork "equivalent" to another.
- Add grace periods or partial-day rules for late returns.

## Decisions

- Compare returned condition to the pre-loan condition report during closeout.
- Record damage discovery time and report time independently to enforce the 24-hour deadline.
- Assign restoration-provider selection to the borrower and payment to the borrower's insurer.
- Represent a lost work by an equivalent replacement, without defining value or authenticity criteria.
- Calculate late fees in whole returned calendar days at 100 euros per day.

Alternatives considered:
- Starting the 24-hour damage deadline at loan return was rejected because the requirement begins at discovery.
- Charging a flat fee for any late return was rejected because the requirement specifies 100 euros per day.
- Having the museum choose the restoration provider was rejected because the requirement gives that choice to the borrower.

## Risks / Trade-offs

- Discovery time may be disputed -> Preserve the borrower report timestamp and the recorded discovery timestamp.
- A damage report can be incomplete -> The implementation should require incident details but does not need to define them in this specification.
- Equivalent replacement may be subjective -> Record the replacement acceptance decision and keep equivalence criteria outside this planning change.
- Partial or calendar-day late periods are ambiguous -> Count whole late calendar days and evaluate partial-day handling separately if discovered.

## Migration Plan

No data migration is identified. Return and incident rules apply to loans closed after this change.
