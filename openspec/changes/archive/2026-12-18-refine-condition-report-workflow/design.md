# Design

## Context

See proposal.md for the motivation. The existing `loan-documents` capability already stores loan agreements, condition reports, photographs, and associated loan materials. The design should refine how those documents are identified and linked to lifecycle moments without creating a separate return report.

## Goals / Non-Goals

**Goals:**
- Represent the pre-shipment and arrival condition reports as distinct lifecycle records.
- Associate each report and its photographs with the relevant loan and loan agreement.
- Make the pre-shipment report and photographs available for the conservator's return comparison.

**Non-Goals:**
- Creating an independent condition report for the return event.
- Defining report fields beyond the condition report and photographs.
- Resolving any photograph storage format or external integration.

## Decisions

- **Model reports by lifecycle role and preparation responsibility.**
  Store or expose the pre-shipment report as a conservator-prepared document and the arrival report as a borrower-prepared document. A lifecycle/event type plus preparer role distinguishes these reports while preserving the existing loan association.

- **Use the pre-shipment report as the return baseline.**
  When a returned artwork is compared, load the conservator-prepared pre-shipment report and photographs for the loan rather than creating or requiring a third report.

- **Surface missing required artifacts as observable validation outcomes.**
  Shipment recording and arrival processing should indicate missing pre-shipment or arrival materials rather than silently accepting incomplete documentation. The exact UI or API presentation is left to implementation.

- **Keep agreement association explicit.**
  Condition reports remain associated with their loan, and the loan continues to link to its agreement number and agreement documents.

## Risks / Trade-offs

- **Incorrectly representing the return comparison as a report** → The design explicitly treats it as a comparison activity against the pre-shipment baseline, not a generated third report.
- **Photographs may exist separately from report text** → The design associates each report with a collection of photographs so retrieval remains complete, while avoiding assumptions about storage implementation.
- **Lifecycle events may be recorded out of order** → The design requires the relevant report availability to be identifiable and exposes missing-report outcomes without filling gaps with assumptions.

## Migration Plan

- Update document and loan lifecycle handling to record the pre-shipment preparer and timing.
- Add arrival report handling for borrower preparation and photographs.
- Add return-comparison access to the pre-shipment report and photographs.
- Preserve existing loan-document retrieval and no separate migration of document content is required.

Rollback is achieved by disabling the new workflow validation and presentation paths while retaining the stored documents, since the design adds no new external system dependency or destructive data migration.
