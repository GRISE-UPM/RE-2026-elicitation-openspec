# Design

## Context

The museum needs to manage incoming loan requests from other museums and foundations. See proposal.md for the confirmed scope of registering requests and reviewing them.

## Goals / Non-Goals

**Goals:**
- Provide a persistent place for registered loan requests.
- Allow museum staff to find a registered request and open it for review.

**Non-Goals:**
- Define review outcomes, approval rules, or decision statuses.
- Define the information fields of a loan request.
- Define artwork selection, transport, insurance, or contractual procedures.

## Decisions

- Use one loan-request capability covering both registration and review, as proposed. This keeps the initial request and its subsequent review in a coherent workflow.
- Treat registration and review as two observable phases. A request is first registered, then made available for review.
- Do not encode unconfirmed workflow states or review outcomes; the implementation shall preserve the requirement to review without inventing decision rules.

## Risks / Trade-offs

- **Missing interview details may leave request fields and review data unspecified** -> Keep this design and the delta spec at the behavior level until confirmed interview information is available.
- **Foundations and museums may be recorded differently** -> Represent the requesting institution only as provided by the confirmed requirement; do not impose an invented categorization or validation rule.
