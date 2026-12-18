# Proposal

## Why

A lent work is most at risk while it travels. The registrar's office wants every loan carried by a company it trusts with works of art, wants each work protected on its own during the journey, and wants someone from the museum travelling with the most valuable works. Today the carrier is arranged by email and phone, and nothing records which carrier a loan uses, how the works are packed or who accompanies them. The museum needs the carrier, the crates and the courier of each loan on record, and the rules checked before the works leave.

## What Changes

- The registrar's office keeps a list of approved fine-art carriers.
- For each approved loan, the registrar's office chooses the carrier from that list. A carrier that is not on the list cannot be chosen.
- Each work of the loan travels in its own crate. A crate holds one work only.
- A work whose declared value is more than one hundred thousand euros travels with a courier, who is a member of the registrar's office (usually Elena herself) and takes decisions during the transport. Such a work cannot be recorded as leaving the museum until its courier is named.

## Capabilities

### New Capabilities
- `loan-transport`: How the works of a loan travel: the list of approved fine-art carriers, the carrier chosen for each loan, the crate of each work, and the courier who accompanies the most valuable works.

### Modified Capabilities
<!-- None: the rules in `loan-requests`, `loan-extensions`, `loan-insurance` and `condition-reports` do not change. Transport concerns works of a loan whose request has already been approved. -->

## Impact

- Builds on `loan-requests`: transport is arranged for the works, identified by inventory (barcode) number, of a loan whose request has the status "approved".
- Reads the value the borrower declares for each work in `loan-insurance` to decide whether a work needs a courier. The insurance rules do not change.
- Adds a second condition to recording a work's departure, which `condition-reports` introduced: besides the departure condition report, a work declared above one hundred thousand euros needs its courier named. The condition-report rule itself does not change.
- People involved: the registrar's office, which keeps the list of carriers, chooses the carrier, records the crates and provides the couriers.
- Replaces the arrangements made by email and phone with the carriers.

## Assumptions

The client did not state these points. Those marked **(in spec)** are needed to make a stated rule testable, so the specs rely on them; change the specs if Elena answers otherwise. The others are kept out of the specs until confirmed.

- **(in spec)** The registrar's office adds carriers to and removes them from the list of approved fine-art carriers. How a carrier becomes approved is not covered (see Open Question 1).
- **(in spec)** One carrier is chosen for the whole loan, so all its works travel with the same carrier, on the way out and back (see Open Question 2).
- **(in spec)** "More than one hundred thousand euros" is strict: a work declared at exactly 100,000 euros does not need a courier.
- **(in spec)** The value compared with one hundred thousand euros is the value the borrower declares for the work on that loan (`loan-insurance`).
- **(in spec)** A work that needs a courier cannot be recorded as leaving the museum until a courier is named for it. This is how "travels with a courier" is enforced, as the departure condition report is in `condition-reports`.
- **(in spec)** "Its own crate" means a crate recorded for a work on a loan holds that work only; the registrar's office records the crate of each work.
- A work whose value the borrower has not declared yet is treated as not needing a courier (see Open Question 5).
- One courier can accompany several works of the same loan (see Open Question 4).
- Choosing a carrier and recording a crate are not, for now, conditions for recording a work's departure (see Open Question 3).
- The specs name the registrar's office for these actions but do not yet refuse other staff.

## Open Questions

To confirm with Elena:

1. How does a carrier get on the list of approved fine-art carriers, who decides, and is the approval reviewed (for example, every year)? What happens to a loan whose carrier is removed from the list before the works travel?
2. Is one carrier chosen for the whole loan, or can the works travel with different carriers, or with a different carrier on the way back?
3. Must the carrier be chosen and every work crated before a work can leave the museum? Who provides the crates: the museum, the carrier or the borrower? Can a crate be reused for a later loan?
4. Does each work above one hundred thousand euros need its own courier, or can one courier accompany several works of the same loan? Does the courier also travel with the works on the way back?
5. If the borrower has not yet declared the value of a work, does it travel with a courier or not? Should the threshold use another value, for example the museum's own valuation?
6. Is the courier always from the registrar's office, or can a conservator or curator act as courier? Who pays the courier's travel?
7. Elena said the carrier monitors the temperature and humidity of the crate during the trip. Must these readings be recorded in the system, and are there limits that trigger an alert?
8. Are there other transport rules, for example climate-controlled trucks, two drivers, or no stops overnight?
