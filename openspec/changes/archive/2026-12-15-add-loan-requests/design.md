# Design

## Context

The repository is a greenfield requirements exercise with no application or established technology stack. See the proposal and loan-requests specification for scope and behavior.

## Goals / Non-Goals

**Goals:** Define a minimal approach for retaining requests and evaluating the two stated rules.

**Non-Goals:** Select a technology stack, automate loan approval, or define the broader loan lifecycle.

## Decisions

- Store the institution, its category, requested artworks, opening date and actual date received together with each request. This supports staff review and rule evaluation; using the entry date instead would misrepresent requests received outside the system.
- Evaluate the institution category and calendar-day difference as separate checks and show their results alongside the request. This preserves incoming requests for review without inventing automatic rejection or approval policies.
- Treat thirty days as inclusive and use calendar dates; this makes the boundary testable. Whether the museum uses a different interpretation needs confirmation with the stakeholder.

## Risks / Trade-offs

- [Institution categories rely on supplied information] → Staff can review the recorded information; verification procedures are not yet specified.
- [The treatment of late or ineligible requests is unknown] → Record and flag them without assuming an ultimate decision; clarify the process with the stakeholder.
- [Receipt date may precede system entry] → Record the actual museum receipt date separately.

## Migration Plan

No existing application or data migration is identified. Introduce storage and review capabilities when implementation begins; rollback depends on the eventual technology and must preserve any recorded requests.
