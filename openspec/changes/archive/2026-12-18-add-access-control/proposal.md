## Why

The museum's loan records and documents must be reliable. Today anyone can change paper files or spreadsheets. The client wants to restrict who can use the system and what they can change, and wants loan records to be permanent.

## What Changes

- Only identified users from the museum can use the system.
- Only the registrar's office can change loan documents.
- Nobody can delete a loan record once it is created.

## Capabilities

### New Capabilities

- `access-control`: who can sign in, what each kind of user can do, and protection of loan records.

### Modified Capabilities

None.

## Impact

Applies to all other capabilities. In particular, approving loans stays restricted to the head of the registrar's office (see `loan-approval`).

## Assumptions

- Borrowers do not have access, since the client listed only museum staff as users and did not answer when asked directly.
- Curators and the conservator can view loan information, because they sign in and cannot change loan documents. The client did not say what they can see.

## Open Questions

- Should the director, who is affected by the problem, have read access?
- Can curators see every loan or only those of their own works?
- Will borrowers ever need access?
