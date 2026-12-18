# Design

## Context

The existing loan request management capability must include confirmed approval authority and a maximum loan duration. See proposal.md for the change motivation.

## Goals / Non-Goals

**Goals:**
- Represent the head of the registrar's office as the approver for every loan.
- Represent the six-month maximum duration in reviewable requirements.

**Non-Goals:**
- No loan-extension process or extension eligibility rules.
- No additional approvers or approval conditions.
- No request-field, workflow, or implementation decisions beyond the confirmed rules.

## Decisions

- Add approval-authority and maximum-duration requirements to the existing `loan-request-management` capability.
- Record exactly six months as the upper bound and treat durations above six months as exceeding the limit.
- Do not add a pass, rejection, or exception process because these outcomes are not confirmed.

## Risks / Trade-offs

- **Implementation details for representing duration could be ambiguous** -> Store and compare the confirmed six-month limit without inventing an additional policy.
