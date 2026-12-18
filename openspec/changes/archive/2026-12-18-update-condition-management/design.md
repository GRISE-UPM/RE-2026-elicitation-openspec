# Design

## Context

The existing `condition-management` capability defines a conservator's pre-departure report and comparison of returned artwork with its initial report. The update adds a borrower-prepared report with photographs upon arrival at the borrowing institution. See `proposal.md` and `specs/condition-management/spec.md`.

## Goals / Non-Goals

**Goals:**
- Preserve the pre-departure report as the baseline for the conservator's return comparison.
- Support the borrower-arrival report without changing existing condition, damage, restoration, or rest-period behavior.

**Non-Goals:**
- Define how the borrower-arrival report relates to, supplements, or replaces the pre-departure report.
- Add deadlines or procedures for preparing or exchanging either report.

## Decisions

- Keep the borrower-arrival report distinct from the pre-departure report until their relationship is clarified. This avoids inferring that the two reports are the same or that one replaces the other.
- Keep the return-comparison baseline explicitly tied to the pre-departure report, as reaffirmed in the second interview.
- Limit the new report requirement to its stated arrival trigger and photographic content. Do not prescribe submission deadlines or additional report contents.

## Risks / Trade-offs

- The relationship between the two reports is unresolved → Preserve each report's stated role and leave report linkage or combined use for clarification.

## Migration Plan

No system implementation or data migration is specified by this planning change.
