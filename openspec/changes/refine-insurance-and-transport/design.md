# Design

## Context

This change refines the existing loan-transport-preparation capability using information obtained during the second client interview.

Existing requirements concerning insurance exemptions, coverage before transportation, insurance certificate deadlines, and regional heritage authorization remain applicable.

## Goals / Non-Goals

**Goals:**

- Restrict carrier selection to approved fine-art carriers.
- Maintain individual crate assignments for transported artworks.
- Apply confirmed artwork-value thresholds for packaging and courier requirements.
- Record borrower-declared artwork values.
- Maintain individual insurance policies for insured loans.
- Record insured amounts, beneficiary information, coverage periods, and exclusions.
- Record transportation expenses covered by the museum.
- Preserve existing insurance preparation requirements.

**Non-Goals:**

- Integrate external insurance or transportation providers.
- Automatically determine or independently verify artwork valuations.
- Execute insurance payments or transportation payments.
- Resolve contradictory or incomplete insurance responsibilities without stakeholder clarification.
- Define new consequences for missing insurance certificates.

## Decisions

### Maintain approved carrier information

Transportation arrangements will reference a carrier from the museum's approved fine-art carrier list.

The organization and maintenance responsibilities for this list require further clarification.

### Maintain artwork-specific transportation requirements

Each artwork will have its own crate assignment.

Custom climate-controlled crates will only be permitted for artworks valued above EUR 200,000.

Artworks valued above EUR 100,000 will require a museum courier assignment.

These thresholds apply to individual artwork values rather than the combined value of an entire loan.

### Maintain borrower-declared artwork values

The value declared by the borrower will be recorded in association with the artwork loan.

For insured artworks, the insured amount must correspond to this declared value.

The procedure for verifying declared values remains unresolved.

### Maintain individual insurance policies

Each insured loan will have a separate insurance policy.

Insurance information will include the provider, insured amount, beneficiary, coverage period, and exclusions.

The museum must be identified as the beneficiary on the insurance certificate.

### Record insurance coverage milestones

The required coverage period begins when the artwork leaves the museum gallery and continues until the artwork is back on display at the museum.

Physical return alone does not establish that the required insurance coverage period has ended.

### Record transportation costs and clarify insurance responsibility

Transportation costs will be recorded as expenses covered by the museum.

The client also stated that the museum covers insurance, while the borrower's insurer pays for restoration of damaged artwork.

The responsibilities for arranging insurance, paying premiums, and paying restoration costs require further clarification.

## Risks / Trade-offs

- Artwork values may be incomplete or inaccurate.
- Approved carrier information may change over time.
- Packaging and courier requirements depend on accurate individual artwork values.
- Insurance responsibility remains partially unresolved.
- The artwork's physical return and return-to-display dates may differ.
- Existing insurance requirements must remain consistent with the new policy information.

## Open Questions

- Must every artwork valued above EUR 200,000 use a custom climate-controlled crate?
- Who verifies the artwork value declared by the borrower?
- Who maintains the museum's approved fine-art carrier list?
- Who assigns the museum courier, and what are the courier's responsibilities?
- Who arranges the insurance policy and pays the insurance premiums?
- How are insurance responsibilities divided between the museum, borrower, and insurance provider?
- Is insurance mandatory for artworks valued at exactly EUR 10,000?
- How should insurance coverage be handled when the return-to-display date changes?

## Migration Plan

Extend the existing transportation and insurance records to support approved carriers, crate assignments, courier assignments, declared values, insurance policies, coverage milestones, exclusions, and transportation costs.

Preserve existing loan preparation records and their associated insurance and regional authorization information.
