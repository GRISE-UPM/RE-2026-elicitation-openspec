# Design

## Context

See proposal.md and specs/loan-user-accounts/spec.md for the motivation and behavior contract. The repository has no application code, persistence layer, or API conventions to extend.

## Goals / Non-Goals

**Goals:**
- Keep borrowing institution accounts distinct from museum staff accounts because their required information differs.
- Let loan records refer to the relevant institution account without copying its contact details into each record.
- Preserve the specified staff roles and name/title-or-role information without assigning permissions.

**Non-Goals:**
- Choose a database, framework, account authentication flow, or API.
- Define staff permissions, account verification, or detailed institution contact fields.

## Decisions

- Model borrowing institution accounts and museum staff accounts as distinct logical account types within the loan-user-accounts capability. A single generic record with interchangeable optional fields was considered, but separating the types keeps their required information and behavior explicit.
- Associate loan requests and loans with the borrowing institution account, as required by the spec, rather than duplicating institution details on each loan record. The spec does not define relationships between staff accounts and individual loan actions.
- Store institution contact details and staff title or role at the level of detail stated in the spec. The interview does not establish a fixed structure for institution contact details or a controlled list of staff titles.
- Leave persistence and identity-management choices open until the project establishes an application architecture; this change defines the record contract only.

## Risks / Trade-offs

- Account records contain personal contact information, but access, retention, and verification rules are unspecified → keep those concerns out of this change and elicit them before implementation requires policy decisions.
- Authentication and staff permissions are not defined → do not infer them from account categories; specify them separately if needed.
- The repository has no implementation conventions → avoid technology-specific commitments until an implementation platform is selected.

## Migration Plan

No migration is identified because the repository contains no application or existing account data.
