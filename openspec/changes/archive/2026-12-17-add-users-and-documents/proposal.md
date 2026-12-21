# Proposal

## Why

The other changes refer to people with different roles, such as the head of the registrar's office and the conservator. The system needs to know who its users are and what role each has. Staff also need to keep a loan's papers together with the loan.

## What Changes

- The system has named users, each with one role: head of the registrar's office, registrar's office staff, curator, conservator or director.
- Each user signs in as themselves, so the system knows their role.
- Several users can work in the system at the same time.
- Some users can be marked as committee members. The committee decides extensions.
- Borrowers do not use the system. The registrar's office records what they send.
- Users can attach documents to a loan and see the documents attached to it.

## Capabilities

### New Capabilities

- `users`: Who can use the system, their roles, signing in, and working at the same time.
- `loan-documents`: Attaching documents to a loan and seeing them.

### Modified Capabilities

None. There are no main specs yet.

## Impact

- Gives a role to the people named in `add-loan-requests` (head of the registrar's office) and `add-loan-return-and-condition` (conservator).
- Defines the committee members who decide extensions in `add-loan-extensions`. Who sits on the committee is still open.

## Rollback Plan

Turn off document attachments. Documents already attached are kept but hidden. Users and roles stay, because other changes depend on them.
