# Tasks

Prerequisite: the extension request model of the archived change `add-loan-extensions` (separate record, submission checks, decision operation) and the `committee` role of `update-loan-approval` are implemented. If they are not, implement them directly with the rules of this change instead of the old ones.

## 1. Thirty days' notice

- [ ] 1.1 Pass the submission date ("today") into the extension submission operation so tests can fix it; verify with a unit test that the recorded extension request keeps the date given
- [ ] 1.2 Add the "Thirty days' notice" check with a named thirty-day constant and the message "an extension must be asked for at least thirty days before the loan's return date"; verify the acceptance tests "Extension of an approved loan is asked for", "Extension asked exactly thirty days before the return date", "Extension asked less than thirty days before the return date" and "Extension asked after the return date has passed" pass, and replace the old test that accepted a request after the return date
- [ ] 1.3 Check that a request refused for lack of notice does not count for "A loan can be extended only once"; verify with a unit test that a request refused on 15 May for a loan returning on 1 June, then a request on 2 May for another such loan, behave independently, and that a refused-at-submission attempt leaves the loan with no recorded extension request
- [ ] 1.4 Give dates to the acceptance tests of "Extension lasts three months at most" and "A loan can be extended only once" that are at least thirty days before the return date; verify those tests still pass

## 2. Loans committee decides

- [ ] 2.1 Restrict approve and refuse of extension requests to the `committee` role, with the message "the loans committee decides on extension requests"; verify the acceptance tests "Head of the registrar's office tries to approve an extension alone", "Head of the registrar's office tries to refuse an extension alone", "Extension request is approved" and "Extension request is refused" pass with the committee deciding
- [ ] 2.2 Rename the list of pending extension requests to "awaiting a decision by the loans committee"; verify with a unit test that a pending extension request appears in it and leaves it once the committee decides

## 3. Integration

- [ ] 3.1 Run the full test suite and verify that every scenario in this change's `specs/loan-extensions/spec.md`, and the extension scenarios of the main spec `loan-tracking`, have a passing acceptance test
- [ ] 3.2 Run `openspec validate update-loan-extensions --strict` and verify it passes

## Workflow follow-up

- Confirm the proposal's open questions with Elena, especially what happens when the return date passes while the committee has not yet decided, and whether the director's approval applies to extensions. Update the change before archiving if the answers differ from the assumptions.
- After archiving, update the Purpose of `openspec/specs/loan-extensions/spec.md` to mention the thirty-day notice and the loans committee's decision.
- Archive the change after review.
