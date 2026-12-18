# Design

## Context

The existing `transport-management` capability covers carrier selection, artwork crates, movement tracking, climate-controlled crate eligibility, and arrival. This change adds museum courier accompaniment and assignment recording without changing those requirements. See `proposal.md` and `specs/transport-management/spec.md`.

## Goals / Non-Goals

**Goals:**
- Represent the strict-above-100,000-euro courier requirement separately from the existing crate threshold.
- Support recording the museum courier assigned to accompany artwork during transportation.

**Non-Goals:**
- Change the existing strictly-above-200,000-euro climate-controlled crate rule.
- Define courier duties, costs, selection criteria, qualifications, or exceptions.
- Change existing carrier, crate, movement, or arrival behavior.

## Decisions

- Treat courier accompaniment as a separate transport requirement rather than extending the custom-crate requirement. The two thresholds apply to different transport considerations and must remain independent.
- Keep the courier threshold strictly above 100,000 euros. Do not infer courier requirements for artworks at or below that value.
- Record the assigned courier in the context of the artwork's transportation, without defining additional courier details or responsibilities.

## Risks / Trade-offs

- Courier identity details, assignment process, accompaniment duration, costs, and exceptions are unspecified → Record only the assignment and preserve these topics as open questions.

## Migration Plan

No system implementation or data migration is specified by this planning change.
