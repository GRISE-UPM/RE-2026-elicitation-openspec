# Design

## Context

This change manages post-preparation loan lifecycle events. Existing `artwork-location` and `artwork-loan-history` capabilities own return/location updates and chronological loan records. This design adds extension, damage, return assessment, display rest, and closure records without reproducing those location requirements.

## Goals / Non-Goals

**Goals:**

- Enforce single, committee-approved extensions of no more than three months.
- Retain extension request while documenting the unresolved deadline policy.
- Record timely or late borrower damage reports.
- Compare returned artwork condition with its pre-departure report.
- Enforce a 48-hour display rest period and registrar-managed closure.
- Invoke existing location and history capabilities at shipment and return events.

**Non-Goals:**

- Re-specifying artwork current-location or loan-history behavior.
- Creating new location/history records in this capability.
- Defining the final resolution of contradictory extension deadlines.
- Automatically judging whether damage is acceptable or deciding liability.

## Decisions

### Track lifecycle records separately

The lifecycle capability will keep extension decisions, damage reports, condition comparisons, rest-period status, and closure records. Loan and artwork identity comes from existing loan and artwork records.

Alternatives considered:

- Add lifecycle fields directly to the artwork record: rejected because it would mix multiple loan lifecycles and overwrite history.
- Re-specify location/history storage: rejected because existing capabilities already own those behaviors.

### Delegate physical return and location updates

When artwork is returned, this workflow will complete lifecycle assessment and call the existing location and history capabilities to update the location and retain the return event. The lifecycle capability will not duplicate their event models or scenarios.

Alternatives considered:

- Record return location here: rejected because `artwork-location` already owns it.
- Maintain a duplicate loan-event log: rejected because `artwork-loan-history` already owns chronological history.

### Represent the extension deadline conflict explicitly

Document the contradictory extension deadlines as an open policy question. Record extension requests and their submission dates without establishing an automatic deadline-based approval or rejection rule before the policy is clarified.

Alternatives considered:

- Automatically reject requests after 30 days: rejected because that conflicts with the possibility of post-return requests.
- Automatically accept post-return requests: rejected because it conflicts with the 30-day notice requirement.

### Start display rest from the confirmed return time

A returned artwork will have a rest end time of 48 hours after the confirmed return event. The system will indicate that the artwork is unavailable for display until the rest period ends.

Alternatives considered:

- Start rest on registrar closure: rejected because artwork returns before closure and should enter rest immediately.
- Permit display during rest if conservator approves: rejected because the requirement sets a fixed 48-hour period.

## Risks / Trade-offs

- **Conflicting extension deadline rules** → Preserve both facts and committee follow-up as open conflict.
- **Damage report discovery time is inaccurate** → Require a reported discovery timestamp and flag missing or inconsistent timestamps.
- **Pre-departure condition report is unavailable** → Prevent completed return assessment until the existing report is linked.
- **48-hour rest period crosses operational schedule changes** → Store the exact return timestamp and calculate the rest end time.

## Open Questions

- Which rule governs extension requests: 30-day notice, requests after the return date, or another clarified policy?
- How should the committee handle an extension request made after the scheduled return date without selecting a rule now?
- From which event is the 24-hour damage-reporting deadline calculated?
- What conditions must be satisfied before registrar staff can officially close a loan?
- How are damage reports communicated to the museum?
- Are there any additional conditions for artwork display after the 48-hour rest period?
