# Design

## Context

See proposal.md for the motivation and specs/loan-lifecycle/spec.md for the behavior contract. The repository contains loan requirements and account specifications but no application implementation, storage technology, or authentication design.

## Goals / Non-Goals

**Goals:**
- Keep each loan's current lifecycle status aligned with its recorded status-changing actions.
- Preserve the actor, action, and occurrence time for each user action on a loan.
- Enforce the one-time extension limit and three-month maximum without losing the prior scheduled return date.

**Non-Goals:**
- Select a database, framework, API, or authentication provider.
- Define user permissions, action-history retention periods, or access controls.
- Change the existing request eligibility, notice-period, or request-approval rules.

## Decisions

- **Keep a current loan status alongside a loan-associated append-only action history.** A status-changing action updates the current status and adds its history entry as one logical operation. This supports quick access to the current state while preserving the journey and actor attribution. Storing only the current status would lose prior events; a full event-sourcing architecture is not justified by the requirements or the repository's lack of an implementation stack.
- **Associate each action with a stable user identity, action type, and occurrence time.** Existing account requirements cover borrowing institutions and museum staff, but the repository does not define authentication or identity keys. The implementation should link the history entry to its authenticated account rather than relying only on a copied display name; the specific identity mechanism remains an implementation choice.
- **Represent an extension as an approved change to the scheduled return date and a one-time eligibility state.** Record the committee approval and the old and new dates in the loan history. Requests after the scheduled due date remain eligible for committee review only while the artwork has not been returned; an approved extension must not exceed three months, and a previously extended loan cannot be extended again.
- **Keep extension approval separate from request approval.** The existing loan-request specification routes requests to the head of the registrar's office, while the elicited extension rule assigns extension approval to the committee. The implementation must preserve those distinct decisions rather than treating one as a substitute for the other.

## Risks / Trade-offs

- [The repository does not define authentication, identity keys, permissions, or history retention] → Resolve these for the implementation and ensure actor attribution and access to history are reviewed before deployment.
- [A status update and its history entry could diverge if only one is persisted] → Persist them atomically or use an equivalent consistency mechanism in the eventual storage design.
- [Late extension requests could be confused with extensions after the artwork is physically returned] → Treat the return date as the scheduled due date; only loans whose artwork remains out are eligible, as specified.

## Migration Plan

The repository has no running application or data to migrate. When implementation is planned, add the lifecycle and history records alongside the existing loan records; no rollback steps are applicable at this planning stage.
