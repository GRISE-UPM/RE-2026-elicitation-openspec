# Proposal

## Why

In interview 1 the specification left open who decides on extension requests, and recorded that a borrower could ask for an extension even after the loan's return date had passed (Elena said so several times, although the interview assistant flagged it as doubtful). Interview 2 settled both points. The loans committee approves or refuses each extension request, as it does for loan requests. A borrower must ask for an extension at least thirty days before the loan's return date, and can no longer ask once the return date has passed.

## What Changes

- **New rule**: only the loans committee approves or refuses a pending extension request. No single member of the museum's staff, including the head of the registrar's office, decides alone.
- **BREAKING** A borrower must ask for an extension at least thirty days before the loan's current return date (new requirement "Extension is asked for at least thirty days before the return date"). A request made later is not recorded, and the borrower is told why.
- **BREAKING** A borrower can no longer ask for an extension once the loan's return date has passed. In the requirement "Borrower asks to extend an approved loan", the sentence saying the request is accepted after the return date is replaced by the opposite rule, and the scenario "Extension asked after the return date has passed" now says the request is not recorded.
- The first scenario of "Borrower asks to extend an approved loan" now states the day the borrower asks, and the approval and refusal scenarios of "Extension takes effect only once approved" now say the loans committee decides.
- Unchanged: only an approved loan can be extended, an extension lasts three months at most, a loan can be extended only once, and the return date changes only once the extension is approved.

## Capabilities

### New Capabilities
<!-- None. -->

### Modified Capabilities
- `loan-extensions`: "Borrower asks to extend an approved loan" refuses a request after the return date instead of accepting it; "Extension takes effect only once approved" names the loans committee as the one who decides; two new requirements, "Extension is asked for at least thirty days before the return date" and "Loans committee decides on extension requests".

## Impact

- People involved: borrowers must ask for an extension earlier; the loans committee now decides on extension requests as well as on loan requests; the head of the registrar's office no longer decides alone.
- `loan-extensions` reuses the `committee` role introduced by the archived change `update-loan-approval`.
- `loan-tracking` is not changed: its scenarios about an approved extension stay valid. Its reminder to the registrar's office thirty days before the return date falls on the last day a borrower can ask for an extension.
- `loan-requests`, `loan-insurance`, `loan-transport` and `condition-reports` are not changed.
- Extension requests already pending wait for the loans committee's decision. Requests already recorded after the return date or less than thirty days before it are not removed by this change (see Open Question 4).
- After archiving, the Purpose of `openspec/specs/loan-extensions/spec.md` should mention the thirty-day notice and the loans committee's decision.

## Assumptions

The client did not state these points. They are assumed for this proposal and kept out of the specs where possible.

- "At least thirty days before the return date" includes the thirtieth day: for a loan returning on 1 June, a request made on 2 May is accepted and one made on 3 May is not. This matches how "at least ninety days before the opening" is read for loan requests.
- The thirty days are counted from the loan's current return date, the one the extension would change.
- A request that is not recorded because it came too late does not count as the loan's one extension request: the "only once" rule counts only recorded requests.
- The borrower gets the same message whether the request is less than thirty days before the return date or after it: an extension must be asked for at least thirty days before the loan's return date.
- The loans committee's decision on an extension is recorded as one decision of the committee, as for loan requests, not as votes of its members.
- The director's approval required for loan requests that include a work insured for more than one hundred thousand euros does not apply to extensions (Open Question 2).

- In interview 2 Elena repeated several times the interview-1 sentence "you can ask for it even after the return date". When the contradiction was pointed out, she corrected herself twice without it ("Loans can be extended once, for up to three months, as long as the committee approves"), and to a direct question she answered: "The latest you can ask for an extension is at least thirty days before the return date." The spec follows that answer.

## Open Questions

To confirm with Elena:

1. The loans committee meets once a month, and a borrower may ask only thirty days before the return date. What happens if the return date passes while the extension request still waits for the committee? Must the works come back, or do they stay at the borrower until the decision?
2. Does an extension of a loan that includes a work insured for more than one hundred thousand euros also need the director's approval?
3. Is the borrower told the reason when an extension is refused?
4. What happens to extension requests already recorded less than thirty days before, or after, the return date under the old rule: does the committee still decide on them, or are they cancelled?
5. Can the museum make an exception and accept an extension asked for less than thirty days before the return date, for example when the borrower's exhibition is extended at short notice?
6. Can an extension take a loan beyond six months in total (for example six months extended to nine)? Elena was asked this in interview 2 but only repeated that a loan can be extended once, for up to three months.
