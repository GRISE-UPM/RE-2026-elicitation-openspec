# Proposal

## Why

A lent work leaves the museum's walls. The museum needs to know that it is insured, and that the museum is paid if the work is damaged or lost. Today the declared values and insurance certificates are kept in paper files and email. Nobody checks in one place that each valuable work is covered before it travels. The museum needs each work's declared value and its insurance certificate recorded with the loan. It also needs to see which works of an approved loan can travel.

## What Changes

- For each work of an approved loan, the borrower declares a value in euros.
- The borrower insures each lent work for the value it declares. It sends an insurance certificate that names the Riverside Regional Museum as beneficiary.
- A certificate that does not name the museum as beneficiary is not accepted.
- A certificate that covers a work for less than its declared value is not accepted for that work.
- A work declared at less than ten thousand euros can travel without insurance.
- The borrower arranges and pays for the insurance. The cover runs from the moment the work leaves the museum until it is back on the museum's wall.
- The certificate is due within one week after the work arrives at the borrower; the registrar's office sees overdue certificates.

## Capabilities

### New Capabilities
- `loan-insurance`: The value declared for each lent work, the insurance certificates the borrower sends for those works, the rules a certificate must satisfy, and whether each work of an approved loan can travel as far as insurance is concerned.

### Modified Capabilities
<!-- None: the rules in `loan-requests` and `loan-extensions` do not change. Insurance concerns works of a loan whose request has already been approved. -->

## Impact

- Builds on the `loan-requests` capability. Insurance applies to the works, identified by inventory (barcode) number, of a loan whose request has the status "approved".
- Interacts with `loan-extensions`: an approved extension changes the loan's return date, which may affect the insurance period (see Open Question 5). This change does not modify extensions.
- People involved: borrowing institutions, which declare values and send certificates, and the registrar's office, which checks whether works can travel.
- Replaces the paper and email tracking of declared values and insurance certificates.

## Assumptions

The client did not state these points. They are assumed for this proposal and kept out of the specs until confirmed.

- "The value it declares" is read literally: the **borrower** declares the value of each work (see Open Question 1).
- The value is declared after the loan request is approved, for each work of the loan, not in the loan request itself. This leaves `loan-requests` unchanged.
- Values are in euros. The ten-thousand-euro threshold is strict: a work declared at exactly 10,000 € must be insured.
- One certificate may cover several works of the same loan. For each work it covers, it states the insured amount.
- "Insures for the value it declares" means the insured amount must be at least the declared value. A higher insured amount is accepted.
- A work under the threshold may still be covered by a certificate if the borrower chooses. A certificate is never required for it.
- The draft proposed that a work of 10,000 euros or more cannot travel until its certificate is accepted. Elena said instead that the certificate arrives within a week after the work arrives, so the spec follows her rule and only flags overdue certificates (see Open Question 2).
- Who records the certificate in the system (the borrower or the registrar's office on receipt) is left open. The spec says the borrower sends it.

## Open Questions

To confirm with Elena:

1. Elena confirmed twice that the borrower gives the value. Can the museum dispute or correct a value the borrower declares?
2. The cover starts when the work leaves the museum, but the certificate is only due a week after the work arrives at the borrower. Can a work of 10,000 euros or more leave the museum before the certificate is received? (Elena did not answer this in interview 1.) What happens if the certificate never arrives?
3. Is the ten-thousand-euro threshold per work, or for the loan as a whole? For example, three works at 5,000 € each.
4. Must the certificate state its period of cover explicitly, so it can be checked against the departure and return dates?
5. When an extension is approved, must the borrower send a new or updated certificate covering the new return date? Can the work stay on loan until it arrives?
6. Must the insurer meet any conditions, such as an approved insurer, or a waiver of the insurer's right to recover from the museum? Is a state indemnity scheme acceptable instead of commercial insurance for public institutions?
7. Does the registrar's office check and accept each certificate, or is it accepted as soon as it is recorded? Can a certificate be rejected for other reasons than those stated?
8. Does a work under ten thousand euros travel at the museum's risk, under the museum's own policy, or entirely at the borrower's risk?
