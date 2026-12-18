# Design

## Context

Greenfield: the repository holds no code yet. The archived change `2026-12-15-add-loan-insurance` designed the insurance model: a declared value per work of a loan (whole euros), a certificate record (loan, beneficiary, date received, insured amount per covered work) checked at submission with separate named checks, and a computed "can travel" status. `loan-transport` reads the same value for its one-hundred-thousand-euro courier rule. This change adjusts that model to the corrections from interview 2 (see proposal.md). The behaviour to build is in `specs/loan-insurance/spec.md` and `specs/loan-transport/spec.md` of this change.

## Goals / Non-Goals

**Goals:**
- One value per work of a loan, now called the insured value and set only by a curator. The insurance and courier rules both read it.
- A new named certificate check for "policy for this loan only", in the same check-then-record pattern as the other checks.
- The overdue status is computed from the planned shipping date, not stored.

**Non-Goals:**
- Blocking a departure when the certificate is missing (proposal.md - Open Question 2).
- Checking that the curator is in charge of the collection the work belongs to (Open Question 3).
- Telling the borrower the insured value or reminding it of the deadline (Open Question 5).
- Moving the shipping date, and certificates for extended loans (Open Questions 1 and 6).

## Decisions

### Rename the value and restrict who sets it
The per-work "declared value" becomes the "insured value", with the same type (whole euros, or none yet) and the same place (the work on that loan). The operation "declare a value" becomes "set the insured value". It is guarded by the role of the person: a curator may set it; a borrower is refused with the message from the spec. Setting it again replaces the earlier value, as before.
- *Alternative*: keep the borrower's value and add a separate curator value. Rejected: the client said the curator sets the value *instead of* the borrower, and two values would leave the thresholds ambiguous.
- The ten-thousand and one-hundred-thousand-euro thresholds read the insured value. Nothing else in `loan-transport` changes.

### Roles
The system needs to tell a curator from a borrower and from the registrar's office. A person has one role: `curator`, `registrar` (member of the registrar's office), or `borrower` (acting for a borrowing institution). The courier rule already needs `registrar`. Authentication stays out of scope; the role is given with each operation.

### Policy kind on the certificate
The certificate record gains a policy kind: `loan` (taken out for this loan) or `annual`. A new named check, **Policy for this loan**, refuses any certificate whose kind is not `loan`. It reports its message together with the other broken rules, as the existing checks do.
- *Alternative*: store the policy period and infer "annual" from its length. Rejected: the client stated the kind of policy, not a length, and a loan of twelve months would be misread.

### Planned shipping date and the deadline
Each work of an approved loan gets a planned shipping date, recorded by the registrar's office (an assumption, proposal.md). The certificate deadline is computed: planned shipping date minus thirty days, inclusive. For a work that requires insurance, its certificate status is:
1. An accepted certificate covers the work for at least its insured value → received.
2. Otherwise, today is after the deadline → overdue.
3. Otherwise → not received (not yet due).

The thirty-day period is a named constant next to the other limits. A work without a planned shipping date has no deadline and is never overdue. The old "seven days after arrival" rule and its constant are removed.

### Migration of existing values
There is no stored data yet (greenfield). If the earlier change has been implemented, existing declared values are dropped, not converted: the client said the borrower's value is not the one that counts. Works of approved loans then show "value not set" until the curator sets it.

## Risks / Trade-offs

- [A work can still ship without an accepted certificate (Open Question 2)] → The overdue status makes the gap visible thirty days ahead. A departure check can be added next to the condition report and courier checks if Elena confirms it.
- [The planned shipping date is an assumption (Open Question 1)] → It is one field per work. Moving it to the loan, or deriving it from the carrier's booking, only changes where the deadline reads it.
- [Any curator can set any work's value (Open Question 3)] → The guard is one role check; restricting it to the curator in charge of the work's collection adds a collection-to-curator lookup without changing the model.
- [The policy kind relies on what the borrower states] → The registrar's office still reads the certificate itself; Open Question 7 asks what wording proves a loan policy.
