# Tasks

## 1. Exhibition & Catalogue Credit

- [ ] 1.1 Add required exhibition and catalogue credit confirmation fields and dispatch gate to loan records; verify unit tests cover confirmed dispatch and missing-credit dispatch rejection.

## 2. Photography Permission

- [ ] 2.1 Implement photography permission tracking defaulting to not permitted, recording grantor, timestamp, and scope on approval or revocation; verify unit tests cover default denial, granting, and revoking permission.

## Workflow follow-up

- Validate the change strictly with `openspec validate add-exhibition-credit-and-photography-rules --strict`.
- Archive the change once proposal and specification review is complete.
