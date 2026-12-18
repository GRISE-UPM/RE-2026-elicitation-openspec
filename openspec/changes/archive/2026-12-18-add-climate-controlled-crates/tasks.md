# Tasks

Prerequisite: the crate, courier and departure guards of the archived change `add-loan-transport` and the insured value of `loan-insurance` are implemented. If they are not, implement them directly with the rules of this change.

## 1. Crate attributes

- [ ] 1.1 Add the required yes/no attributes `custom` and `climateControlled` to the crate of a work on a loan, and treat crates recorded without them as "no"; verify with a unit test that a recorded crate shows both attributes and that the existing tests "Crate is recorded for a work" and "Second work in the same crate" still pass once their fixtures give both attributes

## 2. Climate-controlled crate rule

- [ ] 2.1 Add the "needs a custom climate-controlled crate" query (insured value of the work on that loan strictly above 20,000 euros; no insured value means no); verify with unit tests at 19,999, 20,000, 20,001 euros and with no insured value
- [ ] 2.2 Add the check to the record-crate operation with the message "a work insured for more than twenty thousand euros travels in a custom crate with climate control"; verify the acceptance tests "Custom climate-controlled crate is recorded for a work above twenty thousand euros", "Standard crate for a work above twenty thousand euros" and "Custom crate without climate control for a work above twenty thousand euros" pass
- [ ] 2.3 Add the departure guard next to the condition-report and courier guards; verify the acceptance tests "Work above twenty thousand euros without a custom climate-controlled crate cannot leave", "Work above twenty thousand euros leaves in its custom climate-controlled crate" and "Work declared at exactly twenty thousand euros" pass, plus a unit test where the insured value is raised from 15,000 to 45,000 euros after a standard crate was recorded and the departure is refused

## 3. Integration

- [ ] 3.1 Update the fixtures of the courier scenarios (works at 100,000 and 250,000 euros) so they have a custom climate-controlled crate, run the full test suite, and verify that every scenario in this change's `specs/loan-transport/spec.md` and in the main spec `loan-transport` has a passing acceptance test
- [ ] 3.2 Run `openspec validate add-climate-controlled-crates --strict` and verify it passes

## Workflow follow-up

- Confirm the proposal's open questions with Elena, especially whether the threshold uses the curator's insured value and whether the crate is required before departure. Update the change before archiving if the answers differ from the assumptions.
- After archiving, update the Purpose of `openspec/specs/loan-transport/spec.md` to mention custom climate-controlled crates.
- Archive the change after review.
