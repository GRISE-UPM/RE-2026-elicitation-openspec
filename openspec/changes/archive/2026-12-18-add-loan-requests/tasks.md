# Tasks

## 1. Setup

- [ ] 1.1 Choose the technology and project layout, record the choice in `design.md`, and verify that an empty project builds and an empty test suite runs
- [ ] 1.2 Add a way to tell apart staff of the registrar's office and its head, and verify with a test that a user is recognised as one or the other

## 2. Collection works and requesting institutions

- [ ] 2.1 Store the works of the collection with their type (painting, sculpture, drawing, installation or other), and verify with tests that a work can be looked up and its type read
- [ ] 2.2 Store requesting institutions with their kind (museum, foundation or public institution), and verify with tests that other kinds are refused

## 3. Registering loan requests (`loan-requests` spec)

- [ ] 3.1 Let staff register a request with institution, works, opening date and arrival date, and verify with tests the scenarios of "Registrar staff register loan requests"
- [ ] 3.2 Refuse works that are not in the collection or are not of an accepted type, and verify with tests the scenarios of "Requested works are paintings, sculptures, drawings or installations of the collection"
- [ ] 3.3 Refuse requesters that are not a museum, foundation or public institution, and verify with tests the scenarios of "Requesting institutions are museums, foundations or public institutions"
- [ ] 3.4 Apply the thirty-day rule on registration in calendar days (design D1, D2, D3), and verify with tests the 45-, 30-, 29-day and after-opening scenarios of "Late requests are rejected"

## 4. Deciding on loan requests (`loan-decisions` spec)

- [ ] 4.1 Let the head approve a pending request, and verify with a test the scenario of "Head of the registrar's office approves loan requests"
- [ ] 4.2 Let the head reject a pending request with a mandatory reason, and verify with tests both scenarios of "Head of the registrar's office rejects loan requests with a reason"
- [ ] 4.3 Refuse decisions by anyone but the head, and verify with a test the scenario of "Only the head of the registrar's office decides on loans"
- [ ] 4.4 Refuse decisions on requests already decided, including late ones (design D6), and verify with tests the scenarios of "Only pending requests can be decided"

## 5. Integration

- [ ] 5.1 Run one request end to end (registered by staff, then approved by the head) and one late request (rejected on registration, then not approvable), and verify that both end in the expected state with the expected reason

## Workflow follow-up

- Confirm decisions D1 to D6 in `design.md` with the head of the registrar's office before implementation.
- Archive the change with `/opsx:archive` once it is reviewed, and commit the result.
