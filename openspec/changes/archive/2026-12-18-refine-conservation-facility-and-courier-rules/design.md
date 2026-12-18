# Design

## Context

See `proposal.md` for motivation and scope. Interview 2 clarified that the museum uses a tiered value-based transport policy:
- `< €10,000`: insurance exemption threshold (`loan-insurance`)
- `> €100,000`: museum courier required (`conservation-and-transport`)
- `> €200,000`: custom climate-controlled crate required (`conservation-and-transport`)

It also established a three-stage condition report chain (pre-departure by conservator → arrival with photographs by borrower → return comparison by conservator) and a formal borrower facility report covering both climate control and security.

## Goals / Non-Goals

**Goals:**
- Unify pre-departure, arrival (with mandatory photo attachments), and return condition reports into a chronological three-stage inspection timeline per loan.
- Model the facility report as a structured pre-dispatch compliance record covering climate ranges and room security.
- Evaluate the €100,000 courier threshold deterministically from the loan's declared insured value.

**Non-Goals:**
- Automated image-diff damage detection on arrival photographs.

## Decisions

- **Typed condition report stages (`pre_departure`, `arrival`, `return`):** Store all three inspection reports in a unified condition-report entity differentiated by stage and author role (`conservator` vs. `borrower`), enforcing `photos.length >= 1` on `arrival` reports.
- **Reusable institutional facility reports:** Associate each facility report with the borrowing institution and a validity date so repeat loans to the same verified venue can reference a current facility report if desired, mitigating the Interview 2 assistant warning about small-loan delays.

## Risks / Trade-offs

- **Facility report delays on small loans (Assistant Warning from Session 2)** → Supporting reusable valid facility reports per borrowing institution reduces friction for repeat small loans without weakening compliance; confirm validity duration if a 3rd session occurs.
