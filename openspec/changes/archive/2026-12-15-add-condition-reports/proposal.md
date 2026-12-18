# Proposal

## Why

A lent work travels, is handled by other people and is shown in another building. If it comes back damaged, the museum must be able to show what state it was in when it left, and to know when the damage happened. Today condition notes are kept on paper, and damage is reported by email or phone with no record of when the borrower found it. The museum needs a condition report on file for each work before it leaves, a recorded comparison when it comes back, a dated record of any damage the borrower reports, and a rest period before the returned work goes back on display.

## What Changes

- Before a work of an approved loan leaves the museum, the conservator records a departure condition report for it. A work cannot be recorded as leaving without one.
- When the work comes back, the conservator compares it with the departure report and records the result: no change, or the changes found.
- The borrower reports any damage to a lent work within twenty-four hours. Damage reported later is still recorded but flagged as late for the registrar's office.
- A returned work rests forty-eight hours after it is back in the museum before it can go back on display.

## Capabilities

### New Capabilities
- `condition-reports`: The condition of each lent work when it leaves and when it returns, the damage the borrower reports while the work is away, and the rest period of a returned work before it goes back on display.

### Modified Capabilities
<!-- None: the rules in `loan-requests`, `loan-extensions` and `loan-insurance` do not change. Condition reports concern works of a loan whose request has already been approved. -->

## Impact

- Builds on the `loan-requests` capability. Condition reports apply to the works, identified by inventory (barcode) number, of a loan whose request has the status "approved".
- Introduces the recording of a work's departure from the museum and its return to it. `loan-insurance` already refers to these dates (cover from departure until return) without recording them; this change gives them a place, without modifying the insurance rules.
- People involved: the conservator, who records departure reports and return comparisons; borrowing institutions, which report damage; and the registrar's office, which follows late damage reports and when works can go back on display.
- Replaces the paper condition notes and the email or phone reports of damage.

## Assumptions

The client did not state these points. Those marked **(in spec)** are needed to make a stated rule testable, so the specs rely on them; change the specs if Elena answers otherwise. The others are kept out of the specs until confirmed.

- **(in spec)** A condition report is made for each work, not for the loan as a whole.
- **(in spec)** "Reports any damage within twenty-four hours" is counted from the moment the borrower discovers the damage, which the borrower states in its report (see Open Question 3).
- **(in spec)** A damage report that arrives after twenty-four hours is still recorded, as late loan requests are, and is flagged as late for the registrar's office.
- **(in spec)** The forty-eight hours of rest start when the work is recorded as back in the museum, not when the return comparison is made (see Open Question 5).
- **(in spec)** A work cannot be recorded as leaving the museum until its departure condition report is on file. This is how "before a work leaves" is enforced.
- A condition report contains at least the date, the conservator who made it and a written description of the work's condition. Photographs and a standard checklist are not required (see Open Question 2).
- Only a conservator records departure reports and return comparisons. The specs name the conservator but do not yet refuse other staff.
- The return comparison has two outcomes: "no change", or "changes found" with a description of the changes. What the museum does next with a changed work (claim on the insurance, restoration) is out of scope.

## Open Questions

To confirm with Elena:

1. Must the departure condition report be made a set time before the work leaves (for example, the day before), or only at some point before departure?
2. What must a condition report contain? Elena mentioned photographs (in an answer she later corrected): are photographs mandatory? A standard checklist? Does the borrower sign it or receive a copy?
3. From when are the twenty-four hours counted: when the damage happens, when the borrower discovers it, or when the work arrives at the borrower? Is twenty-four hours realistic for distant venues (the interview assistant flagged it as possibly too short)? Elena first said the borrower writes the condition report on arrival, then corrected herself: does the borrower also make its own report when the work arrives?
4. What happens when the borrower reports damage: does the conservator travel, must the work come back early, is the insurer informed? Does a late report have consequences for the borrower?
5. Do the forty-eight hours start when the work is back in the museum or when the conservator has compared it with the departure report? Can a work go back on display before the comparison is made?
6. If the return comparison finds damage that the borrower never reported, what does the museum do? Is it recorded against the borrower?
7. Does the conservator also check the work during the loan, for example at the borrower's premises, or when a loan is extended?
8. Is the rest period the same for every work, or longer for some materials (paintings on panel, textiles, works on paper)?
