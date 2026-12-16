# Tasks

## 1. Confirm time-based rules

- [ ] 1.1 Clarify whether the six-month maximum includes an extension, whether an extension request deadline exists, when the 24-hour damage-report period starts, what packaging rules apply at or below EUR 200,000, and how partial days and time zones affect late fees; update the affected proposal, spec, and design artifacts, then verify they express the confirmed rules without adding an unconfirmed deadline

## 2. Establish approved loan records and terms

- [ ] 2.1 Implement lifecycle records for approved loans and their agreements; verify automated tests cover agreement creation and association with the approved loan, and document the agreement workflow
- [ ] 2.2 Enforce the six-month loan-duration maximum and the single extension of up to three months after committee approval, applying the clarified relationship between the maximum and extension; verify automated tests cover the confirmed duration limit and extension cases and document the term rules

## 3. Manage insurance and transport

- [ ] 3.1 Implement insurance assessment records and coverage checks from departure through return to the gallery; verify automated tests cover continuous and insufficient coverage and document the assessment workflow
- [ ] 3.2 Implement carrier selection from the museum's approved fine-art carrier list and require custom climate-controlled crates for artworks valued above EUR 200,000; verify automated tests cover approved and unapproved carriers and the stated above-threshold crate requirement, without encoding an unconfirmed packaging rule for other values, and document the transport rules
- [ ] 3.3 Implement shipment coordination and artwork location history; verify automated tests cover recording and retrieving shipment and location updates and document how staff maintain the history

## 4. Record condition, damage, and return

- [ ] 4.1 Implement pre-departure condition reports and return comparisons by the conservator; verify automated tests cover report creation and comparison with the original report and document the condition workflow
- [ ] 4.2 Implement borrower damage report recording and the confirmed 24-hour timing rule, and record artwork return to the gallery; verify automated tests cover report recording and any confirmed timeliness outcomes plus return recording, and document the reporting and return steps

## 5. Assess late-return fees

- [ ] 5.1 Implement the EUR 100 per-day late-return fee using the confirmed day-counting rules; verify automated tests cover on-time, late, and multi-day late returns and document how fees are calculated

## 6. Verify the complete loan lifecycle

- [ ] 6.1 Verify an approved loan can move from agreement through departure, shipment and location updates, and return, with insurance and condition information available at the appropriate stages
