# Design

## Context

The project is greenfield. Earlier changes already name the people who act on loans (registrar staff, the head of the registrar's office, the conservator) and limit some actions to them; this change adds who may sign in at all and protects loan documents and records. See `proposal.md` for the motivation and `specs/access-control/spec.md` for the required behaviour.

The statement is short, so several of its points can be read in more than one way. The decisions below record how this change reads them. Each one must be confirmed with the head of the registrar's office; if the answer differs, the spec changes too.

## Goals / Non-Goals

**Goals:**
- One list of roles used by every capability: registrar staff, head of the registrar's office, curator and conservator.
- A single check for changes to loan documents, and no way to delete a loan record.

**Non-Goals:**
- How people are registered as users and who manages the user list.
- What curators can do beyond signing in and consulting.
- Passwords, sign-in methods and session rules, which depend on the technology still to be chosen.

## Decisions

### D1. The head of the registrar's office is part of the registrar's office
"People from the registrar's office" includes its head, who can therefore sign in and change loan documents.

### D2. "Four curators" describes the museum today, not a limit
The system has a curator role. It does not refuse a fifth curator.
*Alternative:* allow at most four curator accounts. Not chosen because a fixed number would need changing whenever the staff changes.

### D3. "Change loan documents" means attach, replace or remove
Consulting a document is not a change, so curators and the conservator can still read them.
*Alternative:* loan documents are visible only to the registrar's office. Not chosen because the conservator needs the condition report to inspect returned works (`loan-return-inspection`).

### D4. The conservator's inspections are not loan documents
The conservator records inspections and damage findings (`loan-return-inspection`), which are not the loan agreement, condition reports or insurance certificate, so this change does not stop the conservator from recording them.
*Open point:* if the condition report on return is meant to be a loan document, the conservator would need registrar staff to attach it. To confirm.

### D5. "Loan record" covers the request and everything kept with it
No loan, including a rejected or late request, and none of its history dates or documents can be deleted. Removing a document (allowed to registrar staff) is read as replacing a wrong file, not as deleting the loan's record.
*Alternative:* documents are part of the record and can never be removed either. Equally possible; to confirm.

## Risks / Trade-offs

- [The readings in D1 to D5 may not match how the museum works] → Confirm each one with the head of the registrar's office in the next interview and update the spec through a new change if needed.
- [Wrong data can never be deleted] → Corrections must be made by recording new information, never by deleting; the earlier specs already work this way.
- [This change depends on several changes that are not archived] → Archive the earlier changes first.
