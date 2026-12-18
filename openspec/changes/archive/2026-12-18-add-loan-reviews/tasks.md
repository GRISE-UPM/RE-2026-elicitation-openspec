# Tasks

## 1. Curator's review

- [ ] 1.1 Let a curator open a request under review, see its loan agreement and condition report read-only, and record agreement or disagreement with the loan period and return date (design D1, D4, D5), and verify with tests the scenarios of "Curator reviews the loan period and return date"

## 2. Fitness to travel

- [ ] 2.1 Let only the conservator record whether each requested work is fit to travel, and verify with tests the scenarios of "Conservator checks that each work is fit to travel"

## 3. Head's decision

- [ ] 3.1 Show both reviews to the head and refuse a decision while either is missing, without making them binding (design D2, D3), and verify with tests the scenarios of "Head sees both reviews before deciding"

## 4. Integration

- [ ] 4.1 Register a request, try to approve it with no reviews, record a curator's disagreement and a "fit to travel" result, then approve it, and verify that the first attempt is refused and the approval keeps the disagreement visible

## Workflow follow-up

- Confirm decisions D1, D3 and D5 in `design.md` with the head of the registrar's office.
- Archive the change with `/openspec-archive-change` once it is reviewed, and commit the result.
