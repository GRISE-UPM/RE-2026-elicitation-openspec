# Tasks

## 1. Carrier Selection

- [ ] 1.1 Record the museum's approved fine-art carrier list and verify carrier selection rejects carriers outside it.
- [ ] 1.2 Verify a carrier on the approved list can be selected for an artwork loan.
- [ ] 1.3 Prevent shipment planning from completing with an unapproved carrier and verify the rejection is observable.

## 2. High-Value Transport

- [ ] 2.1 Record artwork value in euros and verify values above 200000 euros trigger custom-crate and climate-control requirements.
- [ ] 2.2 Verify exactly 200000 euros does not trigger the enhanced transport requirements.
- [ ] 2.3 Verify high-value works cannot complete shipment planning without a custom crate or climate control.

## 3. Integration Verification

- [ ] 3.1 Cover approved and rejected carrier cases together with the 200000-euro boundaries and verify all combinations behave according to the specification.
- [ ] 3.2 Run project tests and strict OpenSpec validation and verify the shipping behavior and specifications pass.
