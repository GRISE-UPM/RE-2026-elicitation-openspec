# Tasks

## 1. Data and Document Model

- [ ] 1.1 Add lifecycle role and preparer metadata for pre-shipment and arrival condition reports, and verify both report types remain associated with the loan and agreement.
- [ ] 1.2 Add photograph attachment support to condition reports, and verify each report can store and retrieve its photographs.

## 2. Pre-Shipment Workflow

- [ ] 2.1 Implement conservator pre-shipment condition report creation, and verify the report and photographs are associated with the loan before shipment.
- [ ] 2.2 Add missing pre-shipment report validation at shipment recording, and verify shipment handling identifies the missing report.

## 3. Arrival Workflow

- [ ] 3.1 Implement borrower arrival condition report creation with photographs, and verify it is stored against the loan.
- [ ] 3.2 Add missing-arrival-photographs validation, and verify the workflow identifies when photographs are omitted.

## 4. Return Comparison Workflow

- [ ] 4.1 Implement return comparison access to the conservator pre-shipment report and photographs, and verify no separate return report is created.
- [ ] 4.2 Add missing-pre-shipment-baseline handling for return comparison, and verify the system identifies that the baseline is unavailable.

## 5. Integration and Verification

- [ ] 5.1 Add or update integration tests for pre-shipment, arrival, and return comparison behavior, and verify all loan-document scenarios pass.
- [ ] 5.2 Update directly related loan-document documentation and run the project validation commands for the changed specification.
