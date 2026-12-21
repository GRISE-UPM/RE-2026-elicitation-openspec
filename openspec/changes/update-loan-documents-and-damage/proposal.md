# Proposal

## Why

Staff need a loan's key papers on the loan's own page, and someone must be able to correct them. Elena also said who restores a damaged work, which the specs do not yet cover.

## What Changes

- A loan's page shows its documents, each with its kind: loan agreement, condition report or other.
- The condition reports recorded before departure appear among the loan's documents. They are still recorded through `loan-condition`, not attached as files.
- The head of the registrar's office can change a document by uploading a new version. Earlier versions are kept. No one else can change a document. Today no one can change one.
- A damaged work shows as awaiting restoration. Only the museum's conservator records that it has been restored.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `loan-documents`: documents shown on the loan's page with their kind; the head can change a document; condition reports listed with the documents.
- `loan-condition`: damaged works await restoration by the conservator.

## Impact

- The insurance certificate in `add-loan-insurance-and-fees` is also a document; if the head changes its file, the certificate's recorded details do not change.
- Damage comes from a borrower's damage report or the conservator's check on return (`loan-condition`).
- Open questions, such as whether a damaged work can still be lent or displayed, are in `openspec/questions-interview-2.md`.
- Users: everyone sees documents; the head of the registrar's office changes them; the conservator records restorations.

## Rollback Plan

Hide document kinds, the change action and the restoration screens. Earlier versions and restoration records stay in the database; the latest version of each document stays shown. No other behaviour changes.
