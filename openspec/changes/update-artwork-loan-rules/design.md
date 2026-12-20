# Design

## Context

The existing `artwork-loans` capability has an approved-loan lifecycle for outgoing loans, with duration, insurance, transport, extension, fee, and history behavior. This change extends that lifecycle to incoming and outgoing loans and adds eligibility, authorization, privacy, paperwork, and reporting controls. See `proposal.md` for motivation and `specs/artwork-loans/spec.md` for the behavior contract.

## Goals / Non-Goals

**Goals:**
- Model a single loan lifecycle for both incoming and outgoing directions.
- Enforce the 6-month initial-duration limit and existing extension rules.
- Record museum-covered insurance and transport, approved carrier selection, courier assignment, borrower-provided insured value, and beneficiary evidence.
- Enforce museum risk exclusions and regional heritage authorization.
- Protect borrower personal data and track required paperwork.
- Provide per-loan status reports and a current-loans dashboard.

**Non-Goals:**
- Integrate with external insurers, heritage authorities, carriers, or courier scheduling systems.
- Define the configured retention period or the exact heritage-authority workflow.
- Define the museum's authoritative fragile/high-value classification data.
- Replace the existing request review, registrar approval, or late-fee behavior.

## Decisions

- Add a `direction` field with `incoming` and `outgoing` values to the loan record. Direction determines which institution is the borrower and which side owns the handling fee, while shared lifecycle rules remain in one workflow.
- Keep operational loan state and immutable transition history together: mutable fields hold current status and dates; append-only records retain activation, eligibility, authorization, insurance, transport, paperwork, and reporting-relevant changes.
- Represent eligibility exclusions as explicit classification flags on the artwork or a lookup against the museum's risk classifications. A loan cannot become active when either `mostFragile` or `mostValuable` is true.
- Store a regional heritage authorization record with authority, decision, decision date, validity period, and evidence reference. Activation checks that the authorization is valid when the work leaves the region.
- Store insurance evidence as separate fields for borrower-provided insured value, certificate reference, museum beneficiary confirmation, and museum-covered insurance confirmation. A certificate is required for insured loans, and no certificate is required below EUR 10,000.
- Store transport as a museum-covered obligation with the selected approved fine-art carrier reference. A courier assignment is required only when the insured value is greater than EUR 100,000.
- Calculate the initial return date by adding up to 6 calendar months from the agreed loan start date. Keep the existing committee extension behavior unchanged unless a later approved requirement explicitly modifies it.
- Model required paperwork as typed records (`loanAgreement`, `conditionReport`, `insuranceCertificate`, `barcodeLabel`) with completion status and completion evidence. The insurance certificate record is conditionally required based on insured value.
- Enforce personal-data minimization through a borrower-data view that exposes only identity and contact fields needed for loan administration. Access checks use loan-administration permissions, and retention deletes or anonymizes borrower data after the configured period without removing non-personal history.
- Build status reports and the current-loans dashboard from the same loan view model, so status, dates, borrower, eligibility, authorization, insurance, transport, paperwork, courier, and return details are consistent.

Alternatives considered:
- Separate incoming and outgoing workflows were rejected because the user needs common lifecycle controls and consistent status reporting.
- Storing insurance and transport as free-text notes was rejected because activation requires testable evidence and carrier/courier decisions.
- Calculating a carrier or courier decision only at report time was rejected because activation must reject missing or unapproved choices immediately.
- Using a single borrower personal-data blob was rejected because it cannot enforce field-level minimization, access, and retention.

## Risks / Trade-offs

- [Risk classifications may change after a loan is registered] -> Snapshot the classification result used for eligibility and retain an audit record of later changes.
- [Regional authorization rules or authority details may vary] -> Store authority, decision, dates, and evidence as data; do not hard-code an authority-specific workflow.
- [A borrower-provided insured value may be disputed] -> Preserve the submitted value and evidence reference, and require staff review before activation.
- [Personal-data deletion can conflict with historical loan evidence] -> Delete or anonymize only borrower personal fields while retaining non-personal loan history.
- [Dashboard queries can become expensive as history grows] -> Query a current-loan index or status projection and retain historical records separately.
- [Calendar-month calculations differ at month ends] -> Use one museum-timezone calendar-month function and test month-end behavior.

## Migration Plan

- Extend existing outgoing loan records with `direction = outgoing` and preserve existing lifecycle fields.
- Backfill existing insurance and transport obligations as explicit museum-covered or legacy responsibility records; do not infer missing evidence.
- Add the new classification, authorization, paperwork, and personal-data fields with explicit unknown/pending states.
- Keep existing active loans readable; block new activation or status changes until required evidence is supplied.
- Roll back schema additions without deleting existing loan history if the feature is disabled.
