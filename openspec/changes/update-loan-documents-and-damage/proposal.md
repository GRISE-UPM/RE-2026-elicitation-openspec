# Proposal

## Why

Staff need a loan's key papers on the loan's own page, and someone must be able to correct them. Elena also said who restores a damaged work, which the specs do not yet cover.

## What Changes

- A loan's page shows its documents, each with its kind: loan agreement, condition report or other.
- The condition reports recorded before departure appear among the loan's documents. They are still recorded through `loan-condition`, not attached as files.
- The head of the registrar's office can change a document. Today no one can change one.
- When a work is damaged, the museum's conservator restores it and records the restoration.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `loan-documents`: documents shown on the loan's page with their kind; the head can change a document; condition reports listed with the documents.
- `loan-condition`: the conservator restores damaged works.

## Impact

- The insurance certificate in `add-loan-insurance-and-fees` is also a document; if the head changes its file, the certificate's recorded details do not change.
- Damage comes from a borrower's damage report or the conservator's check on return (`loan-condition`).
- Open question: Elena said that the borrower's insurer pays for the restoration, but also that the museum pays the insurance. Who pays is left out of the specs until she confirms.
- Other open questions are in `openspec/questions-interview-2.md`.
- Users: everyone sees documents; the head of the registrar's office changes them; the conservator records restorations.

## Rollback Plan

Hide document kinds, the change action and the restoration screens. Restoration records stay in the database. No other behaviour changes.
