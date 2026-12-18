# Design

## Context

Greenfield: the repository holds no code yet. The archived change `2026-12-15-add-loan-extensions` designed an extension request as a separate record linked to an approved loan, with its submission date, the loan's return date at the time of asking, a status (`pending`, `approved`, `refused`), named checks run at submission, and a decision operation guarded by a single role check accepting the head of the registrar's office. The archived change `2026-12-18-update-loan-approval` added the `committee` role for loan-request decisions. This change adds one submission check and moves the extension decision to the `committee` role (see proposal.md - Why). The behaviour to build is in `specs/loan-extensions/spec.md` of this change.

## Goals / Non-Goals

**Goals:**
- The notice period is one named check among the existing extension checks, with a named thirty-day constant.
- The extension decision reuses the `committee` role and the same refusal pattern as loan-request decisions.

**Non-Goals:**
- What happens when the return date passes while an extension request is still pending (proposal.md - Open Question 1).
- The director's approval for extensions (Open Question 2).
- Cancelling extension requests recorded under the old rule (Open Question 4).

## Decisions

### Notice check at submission
A new check, **Thirty days' notice**, passes when the submission date is on or before the loan's current return date minus thirty days (return 1 June → last day 2 May). It runs with the other checks and adds its message to the list of broken rules, so a request asked for too late is not recorded. A request after the return date fails the same check; no separate check is needed, which keeps one message for both cases (proposal.md - Assumptions).
- *Alternative*: a second check "return date not passed" with its own message. Rejected: it can never fail without the notice check also failing, so it would only duplicate the message.

The submission date is "today" as given to the operation (a clock passed in), so acceptance tests can fix the date used in the scenarios. The "Once per loan" check counts only recorded extension requests, so a request refused at submission for lack of notice does not use up the loan's one extension.

### Decision restricted to the loans committee
The guard on approve and refuse for extension requests changes from the head of the registrar's office to the `committee` role. Any other role is refused with "the loans committee decides on extension requests" and the extension request stays pending. Approval still sets the loan's return date in the same operation; refusal changes nothing else.

### List awaiting a decision
"Extension requests awaiting a decision by the loans committee" lists pending extension requests, as the existing list did. Only its name and owner change.

## Risks / Trade-offs

- [The committee meets once a month, so a request asked thirty days ahead may still be pending on the return date (Open Question 1)] → The loan keeps its current return date and the return reminder of `loan-tracking` still fires; nothing is blocked. A rule can be added once Elena answers.
- [Extension requests recorded under the old rule after or close to the return date (Open Question 4)] → The new check runs only at submission, so they stay pending for the committee. No data migration.
- [Role check without real authentication] → Same as for loan requests: the role is one guard and can later be tied to named committee members.
