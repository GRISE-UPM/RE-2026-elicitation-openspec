
# Design

## Context

This change introduces a structured artwork loan-request workflow based on requests received by the registrar's office through email. Existing artwork records and loan history provide the context for managing loan requests.

## Goals / Non-Goals

**Goals:**

- Register and maintain artwork loan requests.
- Enforce borrowing institution eligibility.
- Preserve registrar review findings and recommendations.
- Record director consultation and specialist input.
- Restrict final approval to the head of the registrar's office.
- Record approval notifications and initiate loan-document preparation.

**Non-Goals:**

- External borrower accounts or a public submission portal.
- Automatic email processing or delivery.
- Automated artwork condition assessment.
- Insurance and transportation management.
- Detailed loan agreement generation and condition report management.

## Decisions

### Represent requests using controlled statuses

Loan requests will use identifiable workflow states, including pending review, pending approval, approved, and declined.

Preparation will only be initiated for approved requests.

### Maintain review and decision records

The system will maintain separate request, review, consultation, and decision information associated with each loan request.

Approval authority will be restricted to the head of the registrar's office.

### Record consultation and notifications

Director consultation, curator and conservator input, and approval notifications will be associated with the relevant loan request.

The precise circumstances requiring additional consultation or approval remain subject to clarification.

## Risks / Trade-offs

- Institution eligibility information may be incomplete.
- Museum policies and approval conditions may change.
- Artwork availability and condition may change during review.
- Detailed user permissions have not yet been established.

## Migration Plan

Introduce structures for loan requests, reviews, consultations, decisions, and preparation status.

Migration of existing artwork and loan records from spreadsheets will be addressed separately.

## Open Questions

- Which additional fields must be recorded for a loan request?
- Is consultation with the director mandatory for every loan?
- Under which circumstances is curator or conservator approval required?
- What is the maximum permitted request-processing time?
- Should approval notifications eventually be sent automatically?
- How should incomplete loan requests be handled?
