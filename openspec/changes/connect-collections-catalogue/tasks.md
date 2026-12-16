# Tasks

## 1. Catalogue Integration Boundary

- [ ] 1.1 Add a read-only catalogue integration adapter with record lookup and availability operations; verify unit tests cover successful reads and unsupported mutations
- [ ] 1.2 Define normalized catalogue record fields for stable identifier, title, and loan-use descriptive data; verify tests map complete and partial source records
- [ ] 1.3 Normalize availability into available, unavailable, or unknown states; verify tests cover each state and missing source conflicts

## 2. Catalogue Lookup and Availability

- [ ] 2.1 Implement catalogue search by stable identifier and supported search criteria; verify success, no-result, and source-failure tests
- [ ] 2.2 Implement availability lookup for an artwork and date period; verify tests cover available, conflicting, and unknown results
- [ ] 2.3 Add timeout, retry, and clear error handling for catalogue outages; verify integration tests preserve draft state and expose failure status

## 3. Loan-Draft Integration

- [ ] 3.1 Add catalogue-artwork selection to outgoing-loan drafts and snapshot the retrieved loan-use fields; verify tests retain the catalogue identifier and source snapshot
- [ ] 3.2 Add unavailable-artwork confirmation to the draft workflow; verify unavailable selections warn staff and unknown availability does not become available
- [ ] 3.3 Prevent catalogue mutation, reservation, or approval operations; verify authorization tests reject any attempted source write

## 4. Audit and Staleness

- [ ] 4.1 Record catalogue lookup and availability timestamps, source status, queried period, and retrieval result with each linked loan draft; verify audit tests include complete metadata
- [ ] 4.2 Detect and display stale catalogue snapshots when later source data differs or refresh fails; verify the UI and API mark stale data without modifying the source
- [ ] 4.3 Add staff views for catalogue retrieval history and availability state; verify authorized users can trace each draft artwork to its catalogue source

## 5. Integration Verification

- [ ] 5.1 Add contract tests for the existing catalogue protocol once it is known; verify required lookup and availability operations pass against the test adapter
- [ ] 5.2 Add end-to-end tests for search, record selection, availability lookup, draft creation, and unavailable-confirmation flows; verify complete and failure paths pass
- [ ] 5.3 Document the catalogue integration boundaries and configuration; verify setup instructions describe read-only access and required source credentials
