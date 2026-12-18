# Design

## Context

Greenfield: the repository holds no code yet. The archived change `2026-12-15-add-loan-requests` designed a loan request with three statuses ("pending", "approved", "refused"), a late flag computed from a thirty-day limit, and two decision operations reserved for the head of the registrar's office. The archived change `2026-12-18-update-insurance-values` introduced roles given with each operation (`curator`, `registrar`, `borrower`) and an insured value per work of a pending or approved request, set by a curator. This change moves the decision to the loans committee, adds the director's approval above one hundred thousand euros, and raises the late limit (see proposal.md - Why). The behaviour to build is in `specs/loan-requests/spec.md` and `specs/loan-tracking/spec.md` of this change.

## Goals / Non-Goals

**Goals:**
- Two separate approvals on a request (the committee's and, when needed, the director's), with the three statuses the borrower sees unchanged.
- One place that decides whether a request needs the director, reading the insured values and the same one-hundred-thousand-euro limit as the courier rule.
- The late limit is a named constant, now ninety days.

**Non-Goals:**
- Scheduling committee meetings, or recording the meeting date of a decision (proposal.md - Open Question 2).
- A director's refusal (Open Question 3).
- Requiring every insured value to be set before a decision (Open Question 4).
- Changing who decides on extension requests (Open Question 7).

## Decisions

### Two new roles: loans committee and director
The role list gains `committee` (the person recording a decision of the loans committee) and `director`. Approve and refuse are allowed only with `committee`; the director's approval only with `director`. Any other role, including the head of the registrar's office (a `registrar`), is refused with the message from the spec and the request is unchanged. Authentication stays out of scope, as before.
- *Alternative*: record each committee member's vote and compute a majority. Rejected: the client spoke of the committee's decision, not of votes or a quorum (Open Question 1).

### Two recorded approvals, one stored status
A request keeps its stored status and gains two fields: the committee's decision (none, approved, refused) and the director's approval (given or not). The status changes only when a decision is recorded:
1. Committee refuses → "refused".
2. Committee approves → "approved" if the request does not need the director or the director has already approved; otherwise it stays "pending".
3. Director approves → "approved" if the committee has already approved; otherwise it stays "pending" with the director's approval kept.

The status is stored, not recomputed on every read, so a later change of an insured value does not silently move an approved loan back to pending (Open Question 4). A decision on a request that is not pending is refused, as before.
- *Alternative*: compute the status from the two approvals and the current insured values each time. Rejected for that reason.

### "Needs the director" check
A request needs the director when at least one of its works has an insured value strictly greater than 100,000 euros. A work with no insured value yet does not count (proposal.md - Assumptions). The limit reuses the courier rule's constant from `loan-transport`, so both rules stay aligned.

### Lists awaiting a decision
"Awaiting a decision by the loans committee" lists pending requests with no committee decision. Pending requests approved by the committee and waiting for the director are not in that list; they form the director's list. Late requests are flagged in the committee's list.

### Late limit
The late flag compares the submission date with the opening date: late when fewer than ninety days separate them, so exactly ninety days is on time. The constant changes from 30 to 90 and the borrower's message reads it. Existing pending requests get the new flag on the next read, since the flag is computed.

## Risks / Trade-offs

- [The director's approval is fixed at the moment of approval (Open Question 4)] → If a value above one hundred thousand euros is set after approval, the loan stays approved; the courier rule still applies at departure. A warning to the registrar's office can be added if Elena asks for it.
- [No director's refusal (Open Question 3)] → A request the director will not approve simply stays pending. Adding a refusal is one more operation that sets "refused".
- [Who acts as `committee` is unknown (Open Question 1)] → The role is one check; it can later be tied to named committee members.
- [Many existing requests become late under ninety days] → The flag does not block anything; the committee still decides.
