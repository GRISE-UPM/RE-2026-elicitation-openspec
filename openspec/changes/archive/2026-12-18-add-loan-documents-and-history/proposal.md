## Why

Staff have to search email archives and paper files to find the loan agreement, the condition report and the insurance papers of a loan, which takes days. The museum wants to stop using paper files and spreadsheets, find every document of a loan quickly, and always know where each work is.

## What Changes

- Each approved loan keeps its loan agreement, condition reports and insurance certificate together.
- The system records the insurance certificate and warns when it is late.
- Each loan has a history with the dates of its main events.
- The system always shows where each work is.

## Capabilities

### New Capabilities

- `loan-documents`: loan agreement, condition reports and insurance certificate of a loan, retrievable together.
- `loan-history`: dated history of each loan, shipment records and the current location of each work.

### Modified Capabilities

None.

## Impact

Builds on the requests and approvals of `add-loan-requests`.

## Assumptions

- The report "made before it left" is separate from the report the borrower writes when the work arrives, because the client mentioned both.
- A loan is overdue on insurance when no certificate is recorded seven days after the work arrives. The client described the deadline but not what the system should do about it; showing it is the minimum that addresses her "mistakes with insurance and dates".
- Shipment data is limited to the shipping company, shipment date and delivery date, because that is all the client mentioned.

## Open Questions

- Who writes the condition report made before the work leaves, and what fields do condition reports contain?
- The borrower writes a condition report when the work arrives, so what is the baseline for the check on return? The client's two answers seem inconsistent.
- What else does the museum need to record about shipping and insurance?
- Should old paper files and spreadsheets be imported?
