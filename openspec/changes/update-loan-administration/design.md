# Design

## Context

The existing `loan-administration` capability records agreements and borrower responsibility for the handling fee on ordinary arrangements. Late-return fees and restoration obligations are specified separately and remain unchanged. See `proposal.md` and `specs/loan-administration/spec.md`.

## Goals / Non-Goals

**Goals:**
- Keep the registrar's signature associated with the existing loan agreement record.
- Represent museum responsibility for insurance and transportation costs alongside the existing handling-fee responsibility.

**Non-Goals:**
- Define a signature technology or workflow, agreement contents, or additional signatories.
- Define fee amounts, payment processing, or cost responsibilities for non-ordinary arrangements.
- Change late-return fees or restoration obligations.

## Decisions

- Record the registrar-signed agreement through the existing agreement record rather than introducing a separate signature process. A separate workflow would add details not established by the client.
- Extend the existing cost-responsibility requirement instead of creating a parallel cost requirement. This keeps the museum's insurance and transportation responsibilities, and the borrower's ordinary-arrangement handling fee, together while retaining their distinction from late-return fees and restoration obligations.

## Risks / Trade-offs

- The meaning of an ordinary arrangement and handling-fee details remain unresolved → Preserve the existing ordinary-arrangement scope and leave the fee amount and calculation unspecified.
- Agreement contents and signature process are not fully defined → Record only the registrar's signature and leave other details open in the proposal.

## Migration Plan

No system implementation or data migration is specified by this planning change.
