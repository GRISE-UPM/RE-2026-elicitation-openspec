# Proposal

## Why

`loan-transport` only records that each work travels in its own crate. It says nothing about the kind of crate, and the change that added it left crate construction and climate requirements open (archived `add-loan-transport`, Open Questions 3 and 7). The client has now said that a work insured for more than twenty thousand euros travels in a custom crate with climate control.

## What Changes

- **New rule**: when the registrar's office records the crate of a work, it also records whether the crate was made for that work (custom) and whether it has climate control.
- **New rule**: a work of an approved loan whose insured value is more than twenty thousand euros travels in a custom crate with climate control. The system does not record such a work in a crate that is not custom or has no climate control, and does not record the work as having left the museum until such a crate is recorded for it.
- A work insured for twenty thousand euros or less may travel in any crate. The rule "Each work travels in its own crate" still applies to every work.
- Unchanged: the list of approved carriers, the choice of carrier, the courier for works worth more than one hundred thousand euros, and the departure condition report.

## Capabilities

### New Capabilities
<!-- None. -->

### Modified Capabilities
- `loan-transport`: new requirement "Works insured for more than twenty thousand euros travel in a custom crate with climate control". "Each work travels in its own crate" is unchanged.

## Impact

- People involved: the registrar's office records the kind of each crate. For works insured for more than twenty thousand euros it must arrange a custom climate-controlled crate before the work can leave. The curator's insured value now also decides the kind of crate.
- `loan-insurance` is not changed. The threshold uses the insured value the curator in charge of the collection sets for the work on that loan, not the amount on the borrower's insurance certificate.
- `condition-reports`, `loan-tracking`, `loan-requests` and `loan-extensions` are not changed. Recording a departure now has one more check, next to the departure condition report and the courier.
- After archiving, the Purpose of `openspec/specs/loan-transport/spec.md` should mention custom climate-controlled crates for works insured for more than twenty thousand euros.

## Assumptions

The client did not state these points. They are assumed for this proposal and kept out of the specs where possible.

- **(in spec)** "Insured for more than twenty thousand euros" means the insured value set by the curator for the work on that loan is strictly above 20,000 euros. A work at exactly 20,000 euros does not need such a crate. This matches the reading of "more than one hundred thousand euros" for the courier.
- **(in spec)** A work that needs such a crate cannot be recorded as having left the museum until a custom climate-controlled crate is recorded for it. This follows the courier rule. It is the only case where a crate is required before departure; for other works, Open Question 3 of `add-loan-transport` is still open.
- **(in spec)** The system refuses to record a crate that is not custom or has no climate control for a work insured for more than twenty thousand euros. If the insured value is raised above the threshold after a plain crate was recorded, the departure check still stops the work.
- "Custom" means the crate was made for that work. "Climate control" means the crate controls the temperature and humidity inside it. The registrar's office states both when it records the crate; the system does not check them.
- The system records no temperature or humidity values, ranges or readings for the crate.
- The rule applies to the outbound trip from the museum. The return trip is Open Question 4.

- **The threshold is uncertain.** In interview 2 Elena first said "custom crates with climate control are only for works worth more than two hundred thousand euros". When asked what kind of crate the other works travel in, she corrected herself explicitly: "Sorry, let me be clear about that. If a work is worth more than twenty thousand euros, it travels in a custom crate with climate control." She then repeated "two hundred thousand" twice, and did not answer when the two figures were put to her. The spec follows her explicit correction (twenty thousand euros), as for her other corrections in interview 2, and the threshold is the first point to confirm (Open Question 0).

## Open Questions

To confirm with Elena:

0. Which threshold is right for a custom climate-controlled crate: more than twenty thousand euros, or more than two hundred thousand euros?
1. Is "insured for more than twenty thousand euros" the insured value the curator sets? Or is it the amount on the borrower's certificate, which may be higher?
2. Must a work above twenty thousand euros have its custom climate-controlled crate recorded before it can leave the museum?
3. What temperature and humidity must the crate keep, and must the system record them or the carrier's readings during the trip?
4. Must the work also come back in the same custom climate-controlled crate?
5. Who provides and pays for the custom crate: the museum, the carrier or the borrower? Can a custom crate be reused for the same work on a later loan?
6. Can a work insured for twenty thousand euros or less travel in a climate-controlled crate if the curator or conservator asks for one?
7. Does the rule depend on the kind of work (painting, sculpture, works on paper) or only on its insured value?
