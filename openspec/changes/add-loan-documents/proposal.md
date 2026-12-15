# Proposal

## Why

Keeping track of the paperwork of each loan is one of the registrar's main headaches: when a question about a loan comes up, the documents have to be found by digging through files. Making sure that artworks are properly insured is another headache.

## What Changes

- The registrar can attach the documents of each loan (for example, the loan agreement and the insurance documents) to that loan.
- The registrar can find all the documents of a loan quickly, starting from the loan, the borrowing institution or an artwork.
- The system points out the loans that have artworks without an insurance document, so that the registrar can make sure they are properly insured.

## Capabilities

### New Capabilities
- `loan-documents`: keeping the paperwork of each loan together with the loan and finding it quickly.

### Modified Capabilities
<!-- None. -->

## Open points (to clarify in interview 2)

- Elena did not say that the lack of insurance must block a shipment; the first draft of this change assumed it, and the review replaced it with a warning. To confirm.
- Who arranges the insurance (the museum or the borrower) and what "properly insured" means are not known yet.
- The full list of documents of a loan is not known yet; only the loan agreement, the insurance and the condition report have been mentioned.

## Impact

New capability. It depends on loans as defined by `loan-lifecycle`.
