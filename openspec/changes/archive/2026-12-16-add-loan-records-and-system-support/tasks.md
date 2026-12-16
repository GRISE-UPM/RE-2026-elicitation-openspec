# Tasks

## 1. Resolve open scope before implementation

- [ ] 1.1 Define the information and actions to coordinate with the collections catalogue, accounting system, email, and calendar, including direction and supported interfaces; update the integration spec and verify each system has explicit acceptance scenarios
- [ ] 1.2 Define role-specific permissions and role membership ownership, plus simultaneous edit and conflict behavior; update the access spec and verify each role and concurrency case is covered
- [ ] 1.3 Define required reports, formats, and representative usability tasks and criteria; update the records and access specs and verify the resulting report and usability scenarios are testable
- [ ] 1.4 Confirm whether historical loans or documents must be imported and document the agreed scope and ownership; verify the migration decision is recorded before implementation
- [ ] 1.5 Confirm which date and insurance comparisons the system must perform and whether inconsistencies are presented for review, warned about, or prevented; update the proposal, spec, and design and verify no unconfirmed response is specified

## 2. Implement loan history, documents, and reports

- [ ] 2.1 Implement persistent loan history and document attachment and retrieval for agreements, condition reports, shipment details, and return information; verify automated tests cover each document type and history retrieval, and document staff usage
- [ ] 2.2 Implement preparation of the agreed reports from loan information; verify automated tests cover each report's required data and document the report workflow
- [ ] 2.3 Implement the confirmed date and insurance review behavior; verify automated tests cover the agreed comparisons and responses, and document how staff review this information

## 3. Implement access and concurrent use

- [ ] 3.1 Implement access restrictions and role-specific permissions for registrar's office staff, curators, the conservator, and the director; verify automated tests cover each permitted and denied role action and document permission administration
- [ ] 3.2 Implement simultaneous use and the agreed concurrent edit behavior; verify automated tests cover concurrent access and conflicting edits, and document how staff see and resolve conflicts
- [ ] 3.3 Implement the agreed usability improvements for representative staff tasks; verify usability evaluation against the defined criteria and document the supported workflows

## 4. Implement integrations

- [ ] 4.1 Implement catalogue coordination through the confirmed interface; verify automated tests cover the agreed catalogue actions and document setup and use
- [ ] 4.2 Implement accounting coordination through the confirmed interface; verify automated tests cover the agreed accounting actions and document setup and use
- [ ] 4.3 Implement email coordination through the confirmed interface; verify automated tests cover the agreed email actions and document setup and use
- [ ] 4.4 Implement calendar coordination through the confirmed interface; verify automated tests cover the agreed calendar actions and document setup and use

## 5. Verify cross-capability behavior

- [ ] 5.1 Verify authorised users can retrieve a complete loan history and its documents, prepare reports, and coordinate work across all confirmed system connections while date and insurance inconsistencies are visible
