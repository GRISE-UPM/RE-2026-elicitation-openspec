# Proposal

## Why

The museum needs to validate artwork loan requests against the stated arrival deadline and the types of organizations eligible to borrow artworks.

## What Changes

- Add validation that a loan request arrives at least 30 days before the exhibition opening date.
- Add validation that the borrower is a museum, foundation, or public institution.

## Capabilities

### New Capabilities

- None.

### Modified Capabilities

- `loan-request-management`: Add loan request deadline and borrower eligibility validation requirements.

## Impact

This change adds requirement-level validation only to the loan-request-management capability. It introduces no additional eligibility criteria or procedures.
