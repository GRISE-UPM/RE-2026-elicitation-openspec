# Proposal

## Why

Loan-related paperwork and supporting information need one central place so staff can retrieve the materials associated with a loan. The interview identified agreements, condition reports and photographs, special handling information, and borrower facility reports as relevant materials.

## What Changes

- Add a loan-document capability to store and retrieve loan agreements, condition reports, photographs, and special handling information in association with a loan.
- Include borrower facility reports documenting the venue's climate control and security.

## Capabilities

### New Capabilities
- `loan-documents`: Store and retrieve documents and reports associated with loans.

### Modified Capabilities

## Impact

- Adds a new loan-document specification; no existing capability requirements change.
- The repository contains requirements and OpenSpec artifacts rather than application code, so implementation technologies and interfaces are not established here.
- The interview does not establish report authorship and timing, document access permissions, or storage and retention policies; this change does not define them.
