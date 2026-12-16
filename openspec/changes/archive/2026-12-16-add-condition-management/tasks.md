# Tasks

## 1. Condition reports and comparison

- [ ] 1.1 Implement recording an artwork's pre-departure condition and comparing its returned condition with the initial report; verify tests cover both recording and comparison.
- [ ] 1.2 Document the condition-report and return-comparison workflow; verify the documentation matches the condition-management specification.

## 2. Damage notifications and restoration responsibility

- [ ] 2.1 In Session 2, clarify whether the borrower's 24-hour damage-reporting period starts when damage occurs or when the borrower discovers it; update the specification before implementing deadline evaluation and verify no start event is assumed.
- [ ] 2.2 Implement the borrower and museum damage-notification timing requirements, applying the clarified borrower deadline trigger; verify tests cover the specified 24-hour limits.
- [ ] 2.3 Implement recording the borrower's restoration-provider choice and the borrower's insurer as payer; verify tests cover both responsibilities and document the workflow.

## 3. Rest period after return

- [ ] 3.1 Apply the 48-hour rest requirement after return; verify tests cover the before-48-hour and 48-hour boundaries and confirm the requirement is not applied solely because of a subsequent shipment.
- [ ] 3.2 Document the return rest-period behavior and its scope; verify the documentation does not extend the requirement to subsequent shipments.
