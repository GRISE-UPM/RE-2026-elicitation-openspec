# Tasks

Prerequisite: the loan-requests domain core (archived change `add-loan-requests`), the declared value of each work (`add-loan-insurance`) and the movement record with its "record departure" operation (`add-condition-reports`) are implemented. If they are not, implement them first.

## 1. Approved carriers and the carrier of a loan

- [ ] 1.1 Add the list of approved fine-art carriers with "add carrier" and "remove carrier" operations; verify the acceptance tests "Carrier is added to the list" and "Carrier is removed from the list" pass
- [ ] 1.2 Add the optional carrier of a loan and the "choose carrier" operation, checking that the loan is approved and the carrier is on the list; verify the acceptance tests "Approved carrier is chosen for an approved loan", "Carrier not on the approved list" and "Carrier for a loan request that is still pending" pass, plus a unit test that a refused loan request is rejected

## 2. Crates

- [ ] 2.1 Add the optional crate identifier of a work on a loan and the "record crate" operation, checking that the work is on an approved loan and no other work on that loan uses the crate; verify the acceptance tests "Crate is recorded for a work" and "Second work in the same crate" pass, plus a unit test that recording the same crate again for the same work is accepted

## 3. Couriers

- [ ] 3.1 Add a minimal staff record (name, department) and the optional courier of a work on a loan, with the "name courier" operation checking that the person belongs to the registrar's office; verify the acceptance tests "Courier is named for a work above one hundred thousand euros" and "Courier who is not from the registrar's office" pass, plus a unit test that one person can be named for two works of the same loan
- [ ] 3.2 Turn the departure check of `condition-reports` into a list of departure guards without changing its behaviour; verify the existing acceptance tests "Work leaves with its departure report on file" and "Work without a departure report cannot leave" still pass
- [ ] 3.3 Add the one-hundred-thousand-euro threshold as a named constant and the courier departure guard (declared value strictly above the threshold requires a named courier; no declared value means no courier required); verify the acceptance tests "Work above one hundred thousand euros without a courier cannot leave", "Work above one hundred thousand euros leaves with its courier" and "Work declared at exactly one hundred thousand euros" pass, plus a unit test for a work with no declared value

## 4. Integration

- [ ] 4.1 Run the full test suite and verify that every scenario in `specs/loan-transport/spec.md` and in the main specs `loan-requests`, `loan-extensions`, `loan-insurance` and `condition-reports` has a passing acceptance test
- [ ] 4.2 Run `openspec validate add-loan-transport --strict` and verify it passes

## Workflow follow-up

- Confirm the proposal's open questions with Elena, especially whether one carrier serves the whole loan, whether carrier and crates are required before departure, and what happens when a work has no declared value. Update the change before archiving if the answers differ from the assumptions.
- Archive the change after review.
