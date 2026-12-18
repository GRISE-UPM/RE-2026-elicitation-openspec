# Design

## Context

The project already defines loan request registration and review in `proposal.md` and `openspec/specs/loan-request-management/spec.md`. This change adds validation rules at registration time. The repository is specification-only; no implementation API or data model has been identified.

## Goals / Non-Goals

**Goals:**
- Express eligibility validation for institution type, artwork type, and receipt timing.
- Make the 30-day boundary deterministic and testable.
- Keep existing review, approval, duration, insurance, agreement, and condition-report behavior intact.

**Non-Goals:**
- Define a user interface or submission channel.
- Define the storage format for requests or institution classifications.
- Change approval decisions or loan duration rules.
- Invent exceptions to the eligibility rules.

## Decisions

- Validate institution, artwork, and timing as independent registration checks. This keeps each rule explicit and allows one loan request to fail because of any unmet requirement.
- Treat only museum, foundation, and public institution as eligible borrower classifications. Other or unknown institutions are ineligible.
- Require every requested artwork to use one of the four allowed types. A request containing any other type is ineligible, rather than allowing a partial loan.
- Compare calendar dates using the exhibition opening date and the registrar receipt timestamp. The request is valid when the opening date is at least 30 calendar days after receipt; receipt on or after the opening date is therefore invalid.
- Present rejection as unsuccessful registration. The existing review workflow remains available only to registered requests.

Alternatives considered:
- Deferring institution and artwork validation until staff review was rejected because eligibility should prevent an unsuitable request from entering the loan process.
- Calculating timing in 30 business days was rejected because the requirement specifies 30 calendar days.

## Risks / Trade-offs

- Institution names may be ambiguous or newly defined -> The implementation should use an explicit institution-type field or confirmed classification rather than inferring eligibility from free text.
- Missing opening dates or receipt timestamps would prevent a reliable timing check -> The request-registration process should require both values before eligibility can be confirmed.
- Mixed requests can contain both eligible and ineligible artworks -> Reject the whole request, consistent with the requirement that a loan request contain only eligible types.

## Migration Plan

No data migration is identified. If the system already stores requests, existing records should retain their current state; eligibility validation applies when a new request is registered or resubmitted.
