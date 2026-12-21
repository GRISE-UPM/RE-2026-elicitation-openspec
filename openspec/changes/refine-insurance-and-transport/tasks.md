# Tasks

## 1. Carrier and Crating

- [ ] 1.1 Add approved fine-art carrier validation to transport coordination; verify unapproved carriers are rejected.
- [ ] 1.2 Add separate crate assignments for every artwork; verify one crate is required per artwork.
- [ ] 1.3 Implement the above-EUR-200,000 custom climate-controlled crate rule; verify at-or-below-threshold behavior does not require it.
- [ ] 1.4 Implement the above-EUR-100,000 museum-courier requirement; verify courier status is retained for high-value artworks.

## 2. Insurance Policy and Certificate

- [ ] 2.1 Add loan-specific insurance policy records and borrower-declared-value coverage; verify one loan cannot reuse another loan's policy details.
- [ ] 2.2 Add museum-beneficiary, coverage-period, and exclusion fields; verify certificates and policies retain museum beneficiary status, gallery-departure-through-back-on-display coverage, and deterioration exclusions.
- [ ] 2.3 Preserve the below-EUR-10,000 exemption and one-week post-arrival certificate deadline; verify existing exemption and deadline tests still pass.

## 3. Reconciliation and Verification

- [ ] 3.1 Record insurance-cost responsibility as unresolved and do not assign museum or borrower liability; verify documentation preserves the museum cost statement and contradiction.
- [ ] 3.2 Add end-to-end transport tests for carrier, crates, couriers, policy, certificate beneficiary, coverage period, exemptions, and deadline.
- [ ] 3.3 Document open insurance responsibility and threshold questions; verify implementation and documentation do not invent contradictory policy resolutions.
