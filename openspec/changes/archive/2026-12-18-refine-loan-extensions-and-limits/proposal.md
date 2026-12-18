## Why

In the second interview the client repeated that a loan is never lent for more than six months, and kept giving two versions of the notice rule for extensions: "at least thirty days before the return date" and "it is fine to ask even after the return date". The first specification took only the first version. This change makes the rules for extensions and loan length consistent with everything she said.

## What Changes

- Extension requests are accepted at any time, including after the return date, but those received fewer than thirty days before the return date are marked as late notice for the committee.
- No loan, including any extension, may last more than six months in total.
- Requests for a loan longer than six months are rejected.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `loan-extensions`: the notice rule no longer rejects late requests, and the maximum length also respects the six-month limit.
- `loan-requests`: new maximum loan period.

## Impact

Changes the behaviour specified in `add-loan-extensions` and adds a rule to `add-loan-requests`.

## Assumptions

- **Notice rule.** The client's answers to questions with dates gave "thirty days before the return date" (five times), and her answers to general questions gave "even after the return date" (about ten times). Treating thirty days as the normal notice and later requests as exceptional for the committee keeps both statements. If the client says the thirty days is a hard limit, restore the previous requirement.
- **Six months.** "We never lend a work for more than six months" is read as a limit on the total time, including an extension. The client did not answer whether the extension counts.

## Open Questions

- Does the six-month limit include extensions? (Not answered.)
- What does the committee check when a request arrives late? (Not answered.)
- Who is on the committee, how often does it meet, and is it the group that approves loans? The client said she would have to check.
- What changes in the documents when an extension is approved? (Not answered.)
