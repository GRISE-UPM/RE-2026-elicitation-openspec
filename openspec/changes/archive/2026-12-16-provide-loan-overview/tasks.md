# Tasks

## 1. Confirm Integration Contracts

- [ ] 1.1 Agree and document artwork and loan identifiers, catalogue and accounting interfaces, authentication, financial fields, and source of truth for each field with the system owners; verify the approved mappings are available before integration implementation begins.

## 2. Build the Registrar Overview

- [ ] 2.1 Implement the loan overview using the existing lifecycle status and scheduled return date; verify automated tests show every tracked loan, current status, and due date, including an extended loan.
- [ ] 2.2 Document how registrar staff find loan status and due dates; verify the documentation matches the implemented overview.

## 3. Integrate the Collections Catalogue

- [ ] 3.1 Check artwork availability synchronously during request submission and reject unavailable or unvalidated requests; verify tests cover available, unavailable, and catalogue-unavailable results.
- [ ] 3.2 Publish each lifecycle status change with its agreed loan reference using retryable, idempotent delivery; verify integration tests cover status updates and retry behavior.
- [ ] 3.3 Document catalogue validation outcomes, status exchange, and recovery from failed status delivery; verify the documented recovery steps match the implementation.

## 4. Integrate the Accounting System

- [ ] 4.1 Implement bidirectional financial-information exchange using the approved field and identifier mappings; verify contract tests cover sending updates and associating returned information with the correct loan.
- [ ] 4.2 Retrieve accounting information when registrar staff request it and show an explicit unavailable state on failure; verify tests cover successful retrieval, service failure, and the absence of stale-as-current data.
- [ ] 4.3 Document the accounting data mapping, exchange behavior, and unavailable state; verify the documentation matches the agreed contract and implementation.

## 5. Verify End-to-End Behavior

- [ ] 5.1 Run the project's complete automated test suite and external-system integration tests; verify request validation, dashboard status and due dates, catalogue status exchange, and accounting information retrieval work together.
