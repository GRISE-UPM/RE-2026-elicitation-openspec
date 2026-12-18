# Design

## Context

Greenfield: the repository holds no code yet. The archived change `2026-12-15-add-loan-transport` designed the crate as an optional identifier on the work of a loan, unique within the loan, with no other attributes. Its departure check list already holds the courier guard for works worth more than one hundred thousand euros, next to the departure condition report of `condition-reports`. The insured value of each work on a loan is set by the curator in `loan-insurance`. This change adds two crate attributes and a rule tied to the insured value (see proposal.md - Why). The behaviour to build is in `specs/loan-transport/spec.md` of this change.

## Goals / Non-Goals

**Goals:**
- The crate rule uses the same check-then-record pattern and the same departure guard list as the courier rule.
- The threshold is defined once and read from the insured value at the time of each check.

**Non-Goals:**
- Temperature and humidity ranges or readings (proposal.md - Open Question 3).
- The return trip (Open Question 4).
- Who supplies or pays for crates, and reuse across loans (Open Question 5).

## Decisions

### The crate gets two yes/no attributes
Recording a crate takes `custom` (made for that work) and `climateControlled`, both required yes/no values. The crate identifier and its uniqueness within the loan stay as they are.
- *Alternative*: a crate type list (standard, custom, custom climate-controlled). Rejected: the client named two separate properties, and the alternative would add a third value no rule uses.

### The rule is checked when the crate is recorded and again at departure
"Needs a climate-controlled crate" is computed as `insured value > 20,000 euros` from the work's current insured value on that loan. The record-crate operation refuses a crate missing either attribute for such a work. The departure operation gets one more guard: if the work needs such a crate, a recorded crate must be custom and climate-controlled. The second check covers a value raised above the threshold after a plain crate was recorded. Both use the message "a work insured for more than twenty thousand euros travels in a custom crate with climate control".
- *Alternative*: check at departure only. Rejected: the client stated the rule about the crate itself, and refusing early tells the registrar's office before it orders the wrong crate.

### Missing insured value
A work with no insured value yet does not need the crate, as for the courier rule. The certificate checks in `loan-insurance` already flag such a work before it ships.

## Risks / Trade-offs

- [Value lowered below the threshold after a custom crate was recorded] → No effect: a custom climate-controlled crate is always allowed.
- [The registrar's office's yes/no answers are trusted] → The system cannot check the physical crate. A link to the carrier's or crate maker's documents can be added if Elena asks for proof.
- [Existing crate records have no attributes] → Treated as "not custom, no climate control", so works above the threshold need their crate recorded again before departure. Acceptable in a greenfield system.

## Migration Plan

Not needed: no system is in production.
