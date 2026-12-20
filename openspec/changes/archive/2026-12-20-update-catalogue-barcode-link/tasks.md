# Tasks

## 1. Barcode lookup and loan link

- [ ] 1.1 Replace primary stable-identifier lookup with exact barcode lookup; verify a valid barcode resolves one catalogue artwork
- [ ] 1.2 Add barcode-to-loan link records with barcode, resolved catalogue identifier, timestamp, and status; verify the link is retained
- [ ] 1.3 Add unknown and ambiguous barcode handling; verify unknown and multiple-match barcodes are rejected without creating a link
- [ ] 1.4 Add barcode lookup tests and documentation; verify valid, unknown, ambiguous, and unavailable-catalogue scenarios pass

## 2. Controlled catalogue writes

- [ ] 2.1 Add server-side catalogue write permission checks; verify unauthorized users cannot write loan details or dates
- [ ] 2.2 Add a strict permitted-field allowlist for loan identity, institution, location, start date, return date, and outcome; verify unrelated fields are rejected
- [ ] 2.3 Implement field-scoped catalogue updates instead of whole-record replacement; verify unrelated catalogue fields remain unchanged
- [ ] 2.4 Add write audit records for actor, fields, timestamp, and result; verify successful and failed writes are retained
- [ ] 2.5 Add controlled-write tests and documentation; verify permitted, unauthorized, and unrelated-field scenarios pass

## 3. Loan location and date synchronization

- [ ] 3.1 Write loan identity, institution, location, and dates when a barcode-linked loan is created; verify the linked catalogue record receives those fields
- [ ] 3.2 Update catalogue loan dates when linked loan start or return dates change; verify the catalogue reflects the current dates
- [ ] 3.3 Update catalogue location and outcome when a linked loan completes or is cancelled; verify the catalogue reflects the current artwork location
- [ ] 3.4 Add pending or retryable catalogue-write records for failed writes; verify a failed catalogue update can be retried without duplicating changes
- [ ] 3.5 Add synchronization tests and documentation; verify create, date-change, completion, cancellation, and retry scenarios pass

## 4. Migration and integration verification

- [ ] 4.1 Add migration for barcode and catalogue-link fields; verify existing links preserve their stable catalogue identifiers
- [ ] 4.2 Backfill unique barcode matches for existing loans; verify missing or ambiguous matches remain explicit and are not guessed
- [ ] 4.3 Run focused barcode lookup, write permission, synchronization, migration, and audit test suites; verify all changed behaviors pass
- [ ] 4.4 Run the project validation command for the change; verify the proposal, delta spec, design, and tasks are accepted
