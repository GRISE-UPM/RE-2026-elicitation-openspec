# Design

## Context

Today a loan request has one decision, by the head of the registrar's office. Users carry a role and a committee mark. Work details come from the catalogue and are not copied. No code exists yet; these choices guide it.

## Goals / Non-Goals

**Goals:**
- Record each approval separately and work out the loan's state from them.
- Keep the existing request states and API shapes.

**Non-Goals:**
- Committee meeting dates, agendas or votes by each member.
- Notifying approvers that a decision awaits them.

## Decisions

- **One approval record per approver kind.** Store a list of decisions on each request: `head`, `committee`, `director`, each approved or rejected, with who and when. The request state comes from the list. Alternative: extra status values such as "awaiting committee". Rejected: it adds states that other capabilities would have to know.
- **Needed approvals are worked out, not stored.** Head and committee are always needed. Director is needed when any work's catalogue value is over €100,000. Alternative: store the list when the request is recorded. Rejected: it copies catalogue data, which `catalogue-integration` forbids.
- **The existing decide endpoint takes an approver kind.** Add an optional `as` field (`head`, `committee`, `director`). Without it the endpoint acts as before for the head. This keeps the public API backwards compatible.
- **Committee make-up is checked when a mark is set.** Count members by role before saving the mark. Alternative: a separate committee table. Rejected: more code for three people.

## Risks / Trade-offs

- [A work's value changes in the catalogue while a request is pending] → The director's approval is needed if the value is over €100,000 at the time of the last approval.
- [The catalogue cannot be reached] → Do not approve a loan until the values can be read; leave it pending.
- [Old clients send only the head's approval and expect "approved"] → The response still returns the request state, which now says pending. Document the change.

## Migration Plan

- Requests already approved or rejected keep their state; give them a `head` decision record.
- Requests pending a decision keep any head decision and now also wait for the committee and, if needed, the director.
- Rollback: see proposal.md, Rollback Plan.
