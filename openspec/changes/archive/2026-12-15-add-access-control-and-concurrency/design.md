# Design

## Context

See `proposal.md` for motivation and scope. Elena identified 9 direct internal users (3 registrar's office staff, 4 curators, 1 conservator, 1 director) who need concurrent access, shared baseline permissions, and a director override capability.

## Goals / Non-Goals

**Goals:**
- Prevent lost updates during simultaneous editing without blocking concurrent readers.
- Combine straightforward role-based baseline permissions with an explicit, auditable break-glass override mechanism for the director.

**Non-Goals:**
- External self-service logins for borrowers, shipping companies, or insurers (Elena identified those groups as indirectly affected stakeholders, not direct system users).

## Decisions

- **Optimistic concurrency control (version tokens):** Attach a monotonic version counter to every mutable loan and artwork aggregate; writes require matching the last read version. *Alternative considered:* Pessimistic record locking, rejected because an open browser tab left idle would block other registrar staff unnecessarily.
- **Explicit override flag with mandatory reason:** Director overrides require a deliberate confirmation step and reason string rather than silently bypassing checks, ensuring full auditability. *Alternative considered:* Silent super-admin bypass, rejected because it weakens accountability on museum loan decisions.

## Risks / Trade-offs

- **Broad shared baseline permissions could enable accidental edits** → Confirm exact per-role edit restrictions (e.g., whether curators are strictly read-only on loans/condition reports and which permissions the director can override) in Session 2.
