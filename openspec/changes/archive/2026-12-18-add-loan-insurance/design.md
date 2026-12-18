# Design

## Context

The existing `loan-request-management` specification already requires the museum to manage insurance for approved artwork loans. See `proposal.md` for the value exemption and continuous coverage period.

## Goals / Non-Goals

**Goals:**
- Define the insurance threshold in euros.
- Define coverage start and end events.
- Preserve insurance management for approved loans that require cover.

**Non-Goals:**
- Define insurers, policies, premiums, claims, or deductibles.
- Define coverage for periods outside loan transport and exhibition.
- Invent exceptions for low-value works.

## Decisions

- Base the insurance decision on the artwork's recorded loan value. Values below 10000 euros are exempt; values at or above 10000 euros require insurance.
- Define the coverage interval with two observable events: departure from the museum gallery and return to the work's wall.
- Treat the return event as inclusive of the moment the work is back on its wall, ending cover immediately after completion of that event.
- Apply the rule only after an approved artwork loan is established.

Alternatives considered:
- Using less-than-or-equal-to logic at 10000 euros was rejected because the requirement exempts only values below 10000 euros.
- Starting cover at loan approval or the museum departure date was rejected because the requirement explicitly starts at departure from the gallery.

## Risks / Trade-offs

- The exact departure or return timestamp may be ambiguous -> Record observable gallery departure and wall-return events as coverage boundaries.
- Artwork value may be missing -> The implementation should require a recorded euro value before deciding whether insurance is mandatory.
- A work may leave and return through several locations -> The coverage period remains continuous between the initial gallery departure and final wall return.

## Migration Plan

No data migration is identified. Insurance decisions and coverage periods apply to newly approved loans and any existing approved loans that are revalidated.
