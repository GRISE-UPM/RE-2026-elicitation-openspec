# Tasks

## 1. Extensions

- [ ] 1.1 Create loan-extension records with approval, prior-extension count, and new end date; verify focused tests reject second extensions and durations over three months.
- [ ] 1.2 Record the 30-day notice rule and post-return request fact as a deadline conflict; verify requests retain the conflict for committee review without selecting a rule.

## 2. Damage and Return Assessment

- [ ] 2.1 Implement borrower damage reports with discovery and submission timestamps; verify reports within 24 hours are timely and later reports are flagged.
- [ ] 2.2 Implement conservator return-condition comparison against the pre-departure report; verify matching and differing conditions are retained.
- [ ] 2.3 Implement the 48-hour returned-artwork display rest period; verify display requests are rejected until the rest deadline passes.

## 3. Closure and Existing-Capability Integration

- [ ] 3.1 Integrate confirmed returns with existing `artwork-location` behavior and loan return events with existing `artwork-loan-history`; verify no lifecycle implementation duplicates those capabilities.
- [ ] 3.2 Implement registrar-only loan closure after return and return assessment; verify premature closure is rejected and closed loans retain the registrar and closure time.

## 4. Integration and Verification

- [ ] 4.1 Add end-to-end lifecycle tests for extension, damage, return, rest, and closure; verify the complete lifecycle preserves existing location and history behavior.
- [ ] 4.2 Document lifecycle operations and the unresolved extension-deadline conflict; verify documentation does not invent a deadline-resolution rule.
