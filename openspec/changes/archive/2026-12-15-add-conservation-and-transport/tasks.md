# Tasks

## 1. Condition Reports & Damage Tracking

- [ ] 1.1 Implement immutable pre-departure condition report creation and side-by-side return comparison by the conservator; verify unit tests cover pre-departure submission, dispatch blocking without a report, and return comparison.
- [ ] 1.2 Implement damage incident logging with 24-hour timeliness evaluation and immediate conservator/registrar alerts; verify unit tests cover ≤24h compliance and >24h deadline breach flagging.

## 2. Gallery Environment & Transport Logistics

- [ ] 2.1 Implement borrowing gallery temperature and humidity verification against configured ranges; verify unit tests cover in-range pass and out-of-range dispatch block.
- [ ] 2.2 Implement approved fine-art carrier registry, courier assignment, and >€200,000 custom climate-controlled crating rule; verify unit tests cover approved vs. unapproved carriers, €200,000 boundary, and missing courier dispatch block.

## Workflow follow-up

- Validate the change strictly with `openspec validate add-conservation-and-transport --strict`.
- Archive the change once proposal and specification review is complete.
