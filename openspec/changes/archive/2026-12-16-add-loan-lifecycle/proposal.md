
# Proposal

## Why

The Riverside Regional Museum needs consistent loan records and a way to track the lifecycle of each loan, including its duration, status, extensions, and late return fees.

## What Changes

- Maintain loan records containing start and return dates, borrower, artwork barcode, condition report, and status code.
- Support updating the status code as the loan progresses.
- Apply a maximum initial loan duration of six months, pending clarification of the combined duration rule.
- Allow only one extension per loan, lasting a maximum of three months.
- Require committee approval before extending the agreed return date.
- Allow extension requests to be submitted after the agreed return date.
- Support calculating and recording late return fees of 100 euros per day.

## Capabilities

### New Capabilities

- `loan-lifecycle`: Maintain loan records and manage loan duration, lifecycle status, extensions, committee approval, and late return fees.

### Modified Capabilities

- None.

## Open Questions

- Does the six-month maximum apply only to the initial loan or to the total duration including extensions?
- Can an initial six-month loan be extended to nine months in total?
- Is there a minimum notice period for submitting an extension request?
- Do late return fees remain payable when an extension is approved retrospectively?
- Who belongs to the committee responsible for approving extensions?
- What are the possible loan status codes?
- What events trigger transitions between loan statuses?
- Is the late return fee applied per loan or per artwork when multiple artworks are involved?
- How are partial days counted when calculating late return fees?

## Impact

- Adds the `loan-lifecycle` OpenSpec capability and its requirements.
- Relates to artwork-management, borrower-management, and loan-request-management.
- No implementation code or external systems are affected by this specification change.
