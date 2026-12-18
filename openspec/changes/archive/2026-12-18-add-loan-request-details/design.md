# Design

## Context

Loan requests are submitted by curators and currently cover eligibility, exhibition timing, approval routing, and agreement numbering. The artwork catalog already defines barcode numbers, and the loan-user-accounts capability defines borrowing institution contact fields. See proposal.md - Why for the motivation.

## Goals / Non-Goals

**Goals:**
- Capture the requested artwork's barcode on every submitted loan request.
- Capture borrower contact information on every submitted loan request.
- Preserve optional borrower work ID information without requiring it.

**Non-Goals:**
- Define a new borrower role or account workflow.
- Infer artwork title, artist, or other catalog fields from a barcode.
- Define eligibility, notice periods, approval, agreement numbering, or request availability rules beyond the existing specifications.

## Decisions

- Store the artwork barcode as the explicit request-to-artwork identifier. The barcode is the confirmed identifier, and the existing artwork catalog specification is the authoritative source for catalog barcode values.
- Reuse borrower name and email address as the required borrower contact fields. The interview confirms these fields; institution-level account fields may be associated with the request where an account is used.
- Keep work ID optional. It is only recorded when supplied by a borrower who has one.
- Reject submission when either the barcode or required borrower contact fields are missing. This makes the resulting request complete and avoids accepting partial submissions.

## Risks / Trade-offs

- [Barcode validation may depend on catalog integration] -> Verify against the existing artwork catalog or availability integration before accepting the request, while keeping the exact integration behavior consistent with current specifications.
- [Institution account data and request-level borrower contact data may duplicate information] -> Associate accounts when available but retain the explicit request details confirmed for submission.

## Migration Plan

No deployment migration is specified. Existing loan-request records can remain unchanged; implementation should validate only newly submitted requests until a separately approved migration strategy is defined.
