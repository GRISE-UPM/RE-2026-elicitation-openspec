# Proposal

## Why

The second interview introduces a late-return fee and provides inconsistent statements about how late an extension can be requested.

## What Changes

- Add the daily late-return fee.
- Refine extension request recording to retain dates without selecting a disputed submission deadline.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `loan-tracking`: Late return fee.
- `loan-extensions`: Request timing information without a disputed deadline.

## Impact

Requirements and scenarios only; no application implementation is included.

## Interview 2 review and traceability

- 15:50:46, 15:51:35, 15:59:14 and 16:36:53: Elena repeatedly quotes the flat 100-euro daily fee. The assistant warned that this might be too low for high-value works; the follow-up elicited the same amount, not a value-dependent formula. Preserve the stated rule provisionally. Partial-day rounding, calculation per work versus per loan, invoicing, exceptions and whether extensions waive accrued fees are unknown.
- 15:51:35 and 15:52:12: Elena said extensions must be requested at least thirty days before the return date. At 15:50:04, 15:53:05, 15:54:35 and 16:36:53 she said requests can be made even after the return date. Asked to resolve the contradiction at 15:53:33, she reaffirmed only the single, three-month, committee-approved extension. Do not select either deadline as binding or automatically reject/accept late requests. Recording dates is a proposed enabling requirement to support eventual clarification, not a policy decision.
- The existing single-extension, maximum three months and committee approval requirements remain intact; treatment of accrued fees after an extension is not established.

Review assistance: ChatGPT. The interview transcript itself is not included in the repository.
