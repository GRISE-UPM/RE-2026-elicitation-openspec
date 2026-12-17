# Design

## Context

This is a greenfield requirements exercise; no technology stack is established. See the proposal and specification for scope.

## Goals / Non-Goals

**Goals:** Support the stated review and decisions without prescribing their order.

**Non-Goals:** Define a voting mechanism, eligibility criteria, or architecture.

## Decisions

- Represent curator review, registrar approval, director decisions, and committee input as distinct concerns. This avoids assuming that any one substitutes for another.
- Leave sequencing and the effect of committee input open rather than guessing.

## Risks / Trade-offs

- Unresolved decision rules prevent a complete workflow design; clarify them in the next interview.
