## Why

In the second interview the client said that borrowers cannot send requests in the system (they send an email to the registrar's office), and that the director and the curators should be able to see loans in the system. The first specification did not include the director and left borrowers open.

## What Changes

- The director can sign in and view loans.
- Borrowers cannot sign in.
- Curators and the conservator can record their reviews without being able to change loan documents.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `access-control`: who can sign in and who can view.

## Impact

Applies to all other capabilities.

## Assumptions

- Recording a curator's agreement or the conservator's check is a review, not a change to loan documents, so the rule that only the registrar's office changes documents is kept.
- Borrowers have no access: the client said requests are sent by email to the registrar's office.

## Open Questions

- Can curators see all loans or only those of their works? The client said only that curators and the director should be able to see loans.
- Does the museum's website also receive requests? The client mentioned it once.
