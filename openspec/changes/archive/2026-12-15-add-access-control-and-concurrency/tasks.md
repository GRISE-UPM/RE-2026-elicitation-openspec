# Tasks

## 1. Authentication & Role Permissions

- [ ] 1.1 Implement user authentication and role model (`registrar`, `curator`, `conservator`, `director`) with baseline permission checks; verify unit tests cover authenticated role access and unauthenticated rejection.
- [ ] 1.2 Implement curator access to loan history and condition reports for lent artworks; verify integration tests confirm curator visibility.

## 2. Concurrency Control & Director Overrides

- [ ] 2.1 Implement optimistic concurrency version checking across loan and artwork mutations; verify concurrency tests cover parallel edits to distinct records and stale-version conflict rejection on the same record.
- [ ] 2.2 Implement auditable director permission override workflow with mandatory reason logging; verify unit tests cover director override logging, missing-reason rejection, and non-director denial.

## Workflow follow-up

- Validate the change strictly with `openspec validate add-access-control-and-concurrency --strict`.
- Archive the change once proposal and specification review is complete.
