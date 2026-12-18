# Design

## Context

The museum loan system is a greenfield requirements exercise. The catalogue is an external system; no write access, scanning, generation, synchronization schedule, or technology is established.

## Goals / Non-Goals

**Goals:** Support the behavior described in the specification.

**Non-Goals:** Select a technology stack or settle rules not established in the interview.

## Decisions

- Keep the capability separate from other loan concerns, so unresolved processes do not impose an assumed workflow.
- Defer technology choices until requirements are clarified rather than selecting a design prematurely.

## Risks / Trade-offs

- Unresolved domain details limit implementation decisions; clarify the questions in the proposal before implementation.
