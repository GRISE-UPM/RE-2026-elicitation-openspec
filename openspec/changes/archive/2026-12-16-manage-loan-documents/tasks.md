# Tasks

## 1. Loan-Scoped Document Storage

- [ ] 1.1 Select a persistence approach compatible with the eventual application stack and record its operational prerequisites; verify the choice and deployment requirements are documented.
- [ ] 1.2 Implement persistence for multiple documents associated with a loan, including agreements, condition reports, photographs, and special handling information; verify automated tests cover storing and retrieving each material type without mixing documents between loans.

## 2. Facility Reports and Retrieval

- [ ] 2.1 Support storing borrower facility reports that document climate control and security without imposing unelicited fields or validation; verify tests preserve the report and its loan association.
- [ ] 2.2 Provide a central way to retrieve all stored materials associated with a loan; verify integration tests retrieve the loan's agreements, condition reports, photographs, special handling information, and facility reports, and update the application documentation to describe the behavior.
