# Design

## Context

This change extends the existing loan-lifecycle-management and loan-document-preparation capabilities using the remaining findings from the second client interview.

Existing requirements concerning loan extensions, artwork location, loan history, damage reporting, return assessment, and loan closure remain applicable.

## Goals / Non-Goals

**Goals:**

- Calculate late-return fees using the confirmed rate of EUR 100 per overdue day.
- Record borrower responsibility for museum handling fees.
- Record lost-artwork replacement obligations.
- Record borrower-selected restoration providers.
- Record the borrower's insurer as responsible for insured restoration costs.
- Retain borrower-prepared arrival condition reports and photographs.
- Preserve existing condition reports and return assessments.

**Non-Goals:**

- Define an unsupported handling-fee amount or formula.
- Define equivalence criteria for replacement artwork.
- Automatically determine liability for uninsured restoration.
- Resolve contradictory extension deadlines.
- Implement payment processing or insurance provider integrations.
- Create external borrower accounts.

## Decisions

### Record late-return fees

The daily late-return fee is EUR 100.

The fee will be calculated using the confirmed number of overdue days.

The procedure for determining chargeable overdue days in cases involving retrospective extensions remains subject to stakeholder clarification.

### Record handling fee responsibility

The borrowing institution will be recorded as responsible for the museum's handling fee.

The client has not specified the amount, calculation method, or payment deadline.

### Record lost artwork replacement obligations

A recorded loss of an artwork will be associated with the borrower's obligation to provide an equivalent replacement artwork.

Equivalence criteria, replacement approval authority, and alternative compensation procedures remain unresolved.

### Record restoration responsibilities separately

Restoration records will identify the provider selected by the borrower.

The borrower's insurer will be recorded as responsible for restoration costs covered by the borrower's insurance.

Uninsured restoration costs and insurance coverage disputes require further clarification.

### Distinguish condition report stages

The pre-departure condition report will remain associated with the loan documentation.

The borrower prepares an arrival condition report with photographs when the artwork arrives at the borrowing institution.

Registrar staff will record the received arrival report and photographs separately from the pre-departure report.

The conservator's existing return assessment will continue to compare the returned artwork with its pre-departure condition report.

The exact procedures for submitting and validating arrival condition reports remain subject to clarification.

## Risks / Trade-offs

- Retrospective extensions may affect the number of chargeable overdue days.
- Partial overdue days and fee exceptions have not been defined.
- Handling fee amounts and calculation methods are unknown.
- Equivalent artwork replacement criteria have not been established.
- Restoration may involve expenses not covered by insurance.
- Arrival condition reports may be incomplete or received late.
- Historical condition documentation must remain distinguishable across the loan lifecycle.

## Open Questions

- How are late-return fees affected by extensions approved after the original return date?
- How are partial overdue days calculated?
- Does the late-return fee apply separately to each artwork in a multi-artwork loan?
- Are there exceptions to the EUR 100 daily late-return fee?
- What is the amount and calculation method of the museum's handling fee?
- When must the handling fee be paid?
- Who determines whether a replacement artwork is equivalent to the lost artwork?
- What happens if an equivalent replacement artwork cannot be provided?
- Who pays for restoration when the artwork is uninsured or the insurer does not cover the damage?
- Who prepares the original pre-departure condition report?
- Who reviews and validates the borrower-prepared arrival condition report?
- What is the deadline for submitting the arrival condition report and photographs to the museum?
- From which event is the existing 24-hour damage-reporting deadline calculated?

## Migration Plan

Extend the existing loan lifecycle and document preparation records to support late-return fees, handling fees, loss obligations, restoration responsibilities, and arrival condition documentation.

Preserve previously recorded loan history, movement events, damage reports, condition reports, and conservator return assessments.
