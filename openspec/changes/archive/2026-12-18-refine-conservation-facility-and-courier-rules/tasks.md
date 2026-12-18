# Tasks

## 1. Arrival Condition Reports & Facility Reports

- [ ] 1.1 Extend condition-report storage to support the borrower `arrival` stage requiring at least one photograph attachment and link it alongside pre-departure and return reports; verify unit tests cover valid arrival submission, missing-photo rejection, and timeline ordering.
- [ ] 1.2 Implement borrower facility report recording and verification covering both climate control ranges and room security; verify unit tests cover pass, climate fail, security fail, and missing-report dispatch block.

## 2. Value-Based Courier Threshold

- [ ] 2.1 Update courier dispatch gate to enforce mandatory courier assignment strictly for insured values `> €100,000` while allowing dispatch without a courier at `<= €100,000`; verify unit tests cover `€100,000`, `€100,001`, and missing-courier block.

## Workflow follow-up

- Validate the change strictly with `openspec validate refine-conservation-facility-and-courier-rules --strict`.
- Archive the change once proposal and specification review is complete.
