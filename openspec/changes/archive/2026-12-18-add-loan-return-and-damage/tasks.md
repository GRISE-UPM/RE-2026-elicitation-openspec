# Tasks

## 1. Conservator role

- [ ] 1.1 Add the conservator as a role distinct from registrar staff (design D3), and verify with a test that a user is recognised as conservator or not

## 2. Return inspection (`loan-return-inspection` spec)

- [ ] 2.1 Show the condition report before departure when an inspection starts, or say that there is none (design D4), and verify with tests the scenarios of "The inspection shows the condition report before departure"
- [ ] 2.2 Let the conservator record "no change" or "damaged" with a description, and verify with tests the scenarios of "The conservator inspects each returned work"
- [ ] 2.3 Allow inspections only of returned works and only by the conservator, and verify with tests the scenarios of "Only returned works are inspected, only by the conservator"
- [ ] 2.4 List returned works that have no inspection yet, and verify with a test the scenario of "The museum can see which returned works are not yet inspected"

## 3. Damage (`loan-damage` spec)

- [ ] 3.1 Let staff record a borrower's damage report with its description and both moments (design D6), and verify with tests the scenarios of "Staff record damage reported by the borrower"
- [ ] 3.2 Mark damage reports received more than twenty-four hours after discovery as late (design D1, D2), and verify with tests the 20-, 24- and 30-hour scenarios of "Damage must be reported within twenty-four hours"
- [ ] 3.3 Link damage found by the conservator to the borrower's report, or mark it as not reported, and verify with tests the scenarios of "Damage found on return without a report is marked as not reported"
- [ ] 3.4 Let staff record the restorer chosen by the borrower and the paying insurer for damaged works only (design D5), and verify with tests the scenarios of "The restoration of a damaged work is recorded"

## 4. Integration

- [ ] 4.1 Return a loan of two works, one reported damaged by the borrower and one found damaged only by the conservator, and verify that both damages are recorded, the second marked as not reported, and both can have a restorer and insurer recorded

## Workflow follow-up

- Implement and archive `add-loan-documents-and-history` before this change.
- Confirm decisions D1 to D6 in `design.md` with the head of the registrar's office before implementation, D5 first.
- Archive the change with `/opsx:archive` once it is reviewed, and commit the result.
