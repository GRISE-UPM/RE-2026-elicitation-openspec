# Proposal

## Why

In interview 1 the specification recorded that the borrower declares the value of each lent work and sends the insurance certificate one week after the work arrives. Interview 2 corrected this. The museum, not the borrower, decides what each work is worth: the curator in charge of the collection sets the insured value. The museum also wants proof of insurance well before a work travels, and it does not accept a borrower's annual policy: each loan must have its own policy.

## What Changes

- **BREAKING** The curator in charge of the collection sets the insured value of each work of a pending or approved loan request. The borrower no longer declares a value.
- The "declared value" becomes the "insured value" in the `loan-insurance` requirements, and in the courier rule of `loan-transport`, which depends on it. The thresholds (ten thousand euros for insurance, one hundred thousand euros for a courier) are unchanged.
- **New rule**: each loan is insured by its own policy. A certificate issued under an annual policy is not accepted.
- **BREAKING** The insurance certificate is due at least thirty days before the work ships, instead of seven days after the work arrives at the borrower. When that date passes without an accepted certificate, the registrar's office sees the certificate as overdue.
- Unchanged: the certificate names the museum as beneficiary, insures the work for at least its insured value, covers the work from its departure until its return, and works under ten thousand euros need no insurance.

## Capabilities

### New Capabilities
<!-- None. -->

### Modified Capabilities
- `loan-insurance`: who sets the value of a lent work (the curator instead of the borrower), a new rule that the certificate comes from a policy for that loan only, and the certificate deadline (thirty days before shipping instead of one week after arrival). "Work is insured for its declared value" is replaced by "Work is insured for at least its insured value", with the same rule. The beneficiary, cover period and ten-thousand-euro requirements are reworded to use the insured value, with the same rules.
- `loan-transport`: the courier requirement uses the work's insured value set by the curator instead of the value declared by the borrower. The one-hundred-thousand-euro threshold does not change.

## Impact

- People involved: the curator in charge of the collection now sets values; borrowers only send certificates; the registrar's office follows certificates against the shipping date.
- `loan-insurance` needs a planned shipping date for each work to compute the deadline. No existing spec records one: loan requests state the opening date and the return date, and `loan-tracking` and `condition-reports` record the actual departure. See Assumptions and Open Question 1.
- `loan-transport`: the courier rule reads the insured value. Its behaviour is the same for the same amounts.
- `loan-requests`, `loan-extensions`, `loan-tracking` and `condition-reports` are not changed.
- Values already declared by borrowers under the old rule are no longer valid: the curator must set the insured value of each work of approved loans that have not yet shipped.

## Assumptions

The client did not state these points. They are assumed for this proposal and kept out of the specs where possible.

- "The curator in charge of the collection" is one curator responsible for the collection the work belongs to. The system does not check which collection a curator is in charge of; any curator may set the value (see Open Question 3).
- The insured value can be set while the request is pending, because the director's approval of works worth more than one hundred thousand euros (stated in interview 2, see `update-loan-approval`) needs the value before the decision. It is set per work, in euros, as the declared value was before. Setting it again replaces the earlier value.
- "Ships" means the date the work is planned to leave the museum. The registrar's office records that planned shipping date for each work of an approved loan. The deadline is thirty days before it: a certificate accepted on that day is on time.
- A certificate is "from an annual policy" when the policy it is issued under covers the borrower's loans over a period, instead of this loan only. The certificate states which kind of policy it comes from.
- A certificate received after the deadline is still accepted if it satisfies the rules; it is only shown as overdue until then. Whether the work may ship without it is not decided (Open Question 2).
- One certificate may still cover several works of the same loan, since they are under the same loan policy.

- In interview 2 Elena kept repeating her interview-1 statements ("the borrower tells us the value", "the certificate arrives within a week after the work arrives"), but each time the contradiction was pointed out to her she corrected herself explicitly: "it's the curator in charge of the collection who sets it" and "the borrower has to send us the insurance certificate at least thirty days before the work ships". The specs follow her explicit corrections.

## Open Questions

To confirm with Elena:

1. Who records the date a work is planned to ship, and when? Is it one date for the whole loan or one per work? What happens to the deadline if the shipping date moves?
2. Can a work of ten thousand euros or more ship without an accepted certificate? Who is told when the certificate is overdue: only the registrar's office, or also the borrower?
3. Can any curator set the insured value, or only the curator in charge of the collection the work belongs to? Can the head of the registrar's office set or correct it?
4. Must the insured value be set before the loan is approved, or can it be set after approval? Can it change once the certificate has been accepted?
5. Can the borrower see the insured value, so it can buy a policy for that amount? When is the borrower told the value?
6. When an extension is approved, must the borrower send a new certificate from the same loan policy covering the new return date?
7. How does the registrar's office tell a loan policy from an annual policy on a certificate? Is there wording the certificate must contain?
8. Who pays for the loan's policy? Elena once said the borrower "only pays our handling fee; we cover the insurance and the transport", then corrected herself only to say that each loan has its own policy. Does the borrower take out and pay for the policy, and is there a handling fee?
