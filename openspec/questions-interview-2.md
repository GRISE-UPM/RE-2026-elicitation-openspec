# Questions for interview 2

Points that interview 1 left unclear, and assumptions the specs make. Ask Elena in everyday words. Tick a question when it is answered and update the specs.

Each question says the change it comes from and what the specs assume now.

## People and roles

- [ ] Do borrowers enter their requests themselves, or does your office enter them for the borrower?
  - From: all changes. Assumed: borrowers do not use the system; the registrar's office records their requests, extension requests and damage reports.
- [ ] Who sends works out, records returns and puts works on display? Any member of staff, or specific people?
  - From: `add-loan-return-and-condition`. Assumed: any museum staff member.
- [ ] If you are away, can someone else approve or reject a loan?
  - From: `add-loan-requests`, `update-loan-approval`. Assumed: no; each needed approval (the head, the committee and, above €100,000, the director) must be given by that person or body.
- [ ] Is the committee that decides extensions the same loans committee that approves loans? Is the registrar's office member on it you or one of your staff?
  - From: `add-loan-extensions`, `update-loan-approval`. Partly answered: the loans committee is the director, one member of the registrar's office and one curator. Assumed: the same committee decides extensions; the registrar's office member can be you or a staff member.
- [ ] What does each person do in the system? For example, can curators or the director change a loan, or only look at it?
  - From: `add-users-and-documents`. Assumed: everyone can see every loan and attach documents; only the named roles make decisions.
- [ ] Does each person have their own sign-in, or does an office share one?
  - From: `add-users-and-documents`. Assumed: each person has their own.
- [ ] Who adds a new member of staff to the system, or removes someone who leaves?
  - From: `add-users-and-documents`. Assumed: not covered.
- [ ] If two people change the same loan at the same moment, what should happen?
  - From: `add-users-and-documents`. Assumed: not defined; several people can work at once.

## Documents

- [ ] What documents do you attach to a loan? For example: the contract, insurance certificate, facility report, photos.
  - From: `add-users-and-documents`, `update-loan-documents-and-damage`. Partly answered: the loan agreement and the condition report. Assumed: any file, marked as loan agreement or other.
- [ ] Should anyone be kept from seeing some documents?
  - From: `add-users-and-documents`. Assumed: every user can see every document.
- [ ] Can a document be removed or replaced? By whom?
  - From: `add-users-and-documents`, `update-loan-documents-and-damage`. Partly answered: the head of the registrar's office can change a document. Assumed: the head can change a document; the specs do not say whether old versions are kept, whether anyone else can change one, or whether a document can be removed.
- [ ] When you change a document, must the old version be kept? Should others be told it changed?
  - From: `update-loan-documents-and-damage`. Assumed: old versions are kept; no one is told.
- [ ] Can you also change a condition report, or an insurance certificate? If you change a certificate, do its dates and beneficiary need checking again?
  - From: `update-loan-documents-and-damage`. Assumed: yes to condition reports, and the conservator compares with the latest one; a certificate's details stay as recorded until corrected.

## Loan requests

- [ ] What must a request include? For example: the exhibition name, its venue, its closing date, the return date, insurance or transport details.
  - From: `add-loan-requests`. Assumed: borrower, artworks and opening date only.
- [ ] When is the return date set, and by whom? Is there a longest loan you allow?
  - From: `add-loan-extensions`. Assumed: the borrower states the return date in the request.
- [ ] Which organisations count as "public institutions"? Universities, libraries, city councils? Foreign ones?
  - From: `add-loan-requests`. Assumed: the borrower states its kind and we trust it.
- [ ] Are the thirty days calendar days? Which date counts as the day a request "arrives"?
  - From: `add-loan-requests`. Assumed: calendar days, from the day it is entered.
- [ ] Are some works never lent? What if a work is already on loan or on display at those dates?
  - From: `add-loan-requests`. Assumed: any work can be requested at any time.
- [ ] If a request asks for several works, can you approve some and reject others?
  - From: `add-loan-requests`. Assumed: the whole request is approved or rejected.
- [ ] Do you give a reason when you reject a request? How does the borrower find out?
  - From: `add-loan-requests`. Assumed: no reason, no notice.
- [ ] Is there a deadline for your decision?
  - From: `add-loan-requests`. Assumed: no deadline.
- [ ] What happens if a request arrives less than thirty days before the opening?
  - From: `add-loan-requests`. In interview 1 Elena did not know. Assumed: it is refused.
- [ ] Requests must arrive at least thirty days before the opening, but you said reviewing one takes about sixty days. How do both fit together?
  - From: `add-loan-requests`. Contradiction in interview 1. Assumed: the thirty-day rule; the sixty days are not in the specs.
- [ ] Can a borrower change or withdraw a request, or cancel an approved loan?
  - From: `add-loan-requests`. Assumed: no.
- [ ] You mentioned arranging insurance and creating a loan agreement. Who does each, and what must they include? Must they be ready before a work leaves?
  - From: interview 1 (Elena listed them as loan steps), `add-loan-insurance-and-fees`. Partly answered for insurance: the museum pays it, it names the museum and must be in place before a work worth €10,000 or more leaves. Assumed: registrar's office staff record it; the loan agreement is still not covered.
- [x] Do you charge the borrower any fees?
  - From: `add-loan-insurance-and-fees`. Answered: the borrower pays only the museum's handling fee; the museum pays insurance and transport.

## Loan approval

- [ ] Who gives the final approval of a loan?
  - From: `update-loan-approval`. Contradiction in interview 2: Elena said the curators decide, then that the loans committee approves every loan, and several times that she, the head of the registrar's office, approves every loan. Assumed: the head and the committee, plus the director above €100,000.
- [ ] Where is each work's value kept? In the collections catalogue?
  - From: `update-loan-approval`, `add-loan-insurance-and-fees`, `add-loan-shipping`. Assumed: each work has a recorded value.

- [ ] How does the committee reach its decision: must all three agree, or is a majority enough? Who writes the decision down?
  - From: `update-loan-approval`. Assumed: the committee decides as one; any one member records its decision.
- [ ] The committee meets once a month, but a request may arrive only thirty days before the opening. What if the meeting comes too late?
  - From: `update-loan-approval`. Assumed: the system ignores meeting dates; a request simply waits for the committee.
- [ ] Does "a work worth more than €100,000" mean any single work in the loan, or the total of all works in it?
  - From: `update-loan-approval`. Assumed: any single work.
- [ ] Where does a work's value come from, and what if it has none?
  - From: `update-loan-approval`. Assumed: from the collections catalogue; a missing value is not covered.
- [ ] The director sits on the committee. When a loan needs the director's approval, does the committee's approval count, or must the director approve separately?
  - From: `update-loan-approval`. Assumed: separately.
- [ ] Must the approvals come in a set order, for example you first, then the committee, then the director?
  - From: `update-loan-approval`. Assumed: no set order in the specs; a rejection by any of them rejects the loan.
- [ ] Do loans you approved before this rule need the committee's approval too?
  - From: `update-loan-approval`. Assumed: no; they stay approved.

## Insurance and fees

- [ ] Who pays for restoring a damaged work: the borrower's insurer or your museum's insurance?
  - From: `update-loan-documents-and-damage`, `add-loan-insurance-and-fees`. Contradiction in interview 2: Elena said the borrower's insurer pays, and also that the museum pays the insurance. Assumed: not in the specs.

- [ ] How much is the handling fee? Is it the same for every loan, or does it depend on the number or value of the works? Who sets it?
  - From: `add-loan-insurance-and-fees`. Assumed: staff enter the amount for each loan.
- [ ] When must the borrower pay the fee? Can the works leave before it is paid?
  - From: `add-loan-insurance-and-fees`. Assumed: no deadline; the works can leave before payment.
- [ ] The cover runs until the work is back on its wall. What if the work goes into storage instead? How long after the return should the certificate last?
  - From: `add-loan-insurance-and-fees`. Assumed: until the work is back on its wall, as Elena said; the specs do not set a date.
- [ ] The cover starts when the work leaves its gallery. How long before it leaves the museum is a work taken down?
  - From: `add-loan-insurance-and-fees`. Assumed: the cover must start no later than the day the work leaves the museum.
- [ ] If a loan is extended or a work comes back late, what happens to its insurance? Who extends it?
  - From: `add-loan-insurance-and-fees`. Assumed: not defined in the specs.
- [ ] Is one certificate enough for all the works in a loan, or do you need one per work?
  - From: `add-loan-insurance-and-fees`. Assumed: one certificate can cover several works.
- [ ] May a work worth less than €10,000 be insured anyway, if the borrower or the curator asks?
  - From: `add-loan-insurance-and-fees`. Assumed: yes; it is allowed but not required.
- [x] Do you need to record anything about transport besides its cost, such as the company, the dates or a courier?
  - From: `add-loan-insurance-and-fees`, `add-loan-shipping`. Answered: the carrier, the courier, the crate, and the shipment and return dates.

## Shipping

- [ ] Who keeps the list of approved carriers? How does a carrier get on it or come off it?
  - From: `add-loan-shipping`. Assumed: the system keeps the list; who changes it is not defined.
- [ ] Is the shipment date the day you plan to send the works, or the day they actually leave? Must it be a set number of days before the opening?
  - From: `add-loan-shipping`. Assumed: the planned date, with no rule about the opening; the actual day each work leaves is recorded separately.
- [ ] Does the whole loan travel on one day with one carrier, or can its works travel separately?
  - From: `add-loan-shipping`. Assumed: one carrier and one shipment date per loan.
- [ ] Who can be a courier? Must it be a conservator or a curator? Does the courier also travel back with the work?
  - From: `add-loan-shipping`. Assumed: any museum user; only the outward trip is checked.
- [ ] Can one courier travel with several valuable works in the same loan?
  - From: `add-loan-shipping`. Assumed: yes; a courier is named for each work, and it can be the same person.
- [ ] "Only works over €200,000 travel in climate-controlled crates": is it forbidden for cheaper works, or just not required? What if a curator asks for one for a fragile work?
  - From: `add-loan-shipping`. Assumed: forbidden for works worth €200,000 or less.
- [ ] Is the €100,000 for a courier the value of each work, or of all the works in the loan together?
  - From: `add-loan-shipping`. Assumed: each work.

## Extensions

- [ ] Can a borrower ask for an extension after the return date has passed?
  - From: `add-loan-extensions`. In interview 1 Elena said yes, then no, then said thirty days before the return date. In interview 2 she said about eight times that a borrower can ask even after the return date, and three times that it must be at least thirty days before. Assumed: at least thirty days before.
- [ ] Can a borrower ask for an extension while the works are already at their exhibition?
  - From: `add-loan-extensions`. Assumed: yes, before or after the works leave.

- [ ] If the committee rejects an extension, can the borrower ask again?
  - From: `add-loan-extensions`. Assumed: no, a loan has only one extension request.
- [ ] Are the three months counted from the current return date? Is a shorter extension allowed?
  - From: `add-loan-extensions`. Assumed: yes to both.
- [ ] What happens if the committee has not decided by the return date?
  - From: `add-loan-extensions`. Assumed: nothing; the old return date stands.
- [ ] Does the borrower get the committee's answer and reason?
  - From: `add-loan-extensions`. Assumed: no notice.

## Condition and damage

- [ ] Who makes the condition report before a work leaves? What goes in it (text, photos)?
  - From: `add-loan-return-and-condition`. Assumed: museum staff record it; contents not defined.
- [ ] Do the twenty-four hours start when the damage happens or when it is found?
  - From: `add-loan-return-and-condition`. Assumed: when it is found.
- [ ] What happens after a damage report, or a late one? Does the work come back early? Who pays?
  - From: `add-loan-return-and-condition`. Assumed: the report is recorded and late ones are marked; nothing more.
- [ ] What happens when the conservator finds new damage on return?
  - From: `add-loan-return-and-condition`, `update-loan-documents-and-damage`. Partly answered: the conservator restores the work. Assumed: the conservator records the restoration and its date.
- [ ] Can a damaged work still go on display or on another loan before it is restored?
  - From: `update-loan-documents-and-damage`. Assumed: not defined in the specs.
- [ ] If a work is damaged while on loan, does the conservator restore it at the borrower's or after it comes back? Does the conservator travel?
  - From: `update-loan-documents-and-damage`. Assumed: not defined; the conservator records the restoration whenever it is done.
- [ ] What should the conservator write down about a restoration? For example, dates, what was done, photos, cost.
  - From: `update-loan-documents-and-damage`. Assumed: the date and a description.
- [ ] Is there only one conservator? If the damage is beyond them, can someone outside the museum restore the work?
  - From: `update-loan-documents-and-damage`. Assumed: only the museum's conservator records restorations.
- [ ] Must the conservator check a returned work before it can go on display?
  - From: `add-loan-return-and-condition`. Assumed: no; only the forty-eight hours' rest blocks display.

## Returns

- [ ] What happens if a work comes back after its return date?
  - From: `add-loan-return-and-condition`, `add-loan-history-and-reports`. Assumed: the return is recorded; while it is late, the work counts as overdue in the reports. Nothing else happens.
- [ ] Does the forty-eight hours' rest also apply to works going into storage, or only to display?
  - From: `add-loan-return-and-condition`. Assumed: only display.
- [ ] Do you track a work while it travels, or only when it leaves and when it comes back?
  - From: `add-loan-return-and-condition`, `add-loan-shipping`. Assumed: only leaving and coming back; the carrier and shipment date are recorded, not the journey.

## Tracking

- [ ] Inside the museum, do you need to know where a work is (which room, on display or in storage)?
  - From: `add-loan-tracking-and-integrations`. Assumed: only "at the museum" or "out on loan at" a borrower.
- [ ] When a loan has several works, is the loan "out" when the first work leaves, or when all have left? "Back" when all have returned?
  - From: `add-loan-tracking-and-integrations`. Assumed: out when the first leaves; back when all have returned.
- [ ] Which loan states do you use day to day? Are there others, such as "cancelled" or "in preparation"?
  - From: `add-loan-tracking-and-integrations`. Assumed: pending a decision, approved, rejected, out on loan, returned.

## History and reports

- [ ] Should the list of all loans also show requests that were rejected or are still waiting for a decision?
  - From: `add-loan-history-and-reports`. Assumed: it lists every loan, and dates are blank until they happen.
- [ ] By "the date it was lent", do you mean the day the work left the museum, or the day the exhibition opened?
  - From: `add-loan-history-and-reports`. Assumed: the day the work left the museum.
- [ ] Should the list also show the planned return date, so you can see which works are due back soon?
  - From: `add-loan-history-and-reports`. Assumed: only the dates lent and returned.
- [ ] Is a work overdue the day after its return date, or do you allow a few days' grace?
  - From: `add-loan-history-and-reports`. Assumed: the day after, with no grace.
- [ ] Should "how many have been returned" count all time, this year, or a period you choose?
  - From: `add-loan-history-and-reports`. Assumed: all time.
- [ ] Do you need the reports split by borrower or by work, or printed for someone such as the director?
  - From: `add-loan-history-and-reports`. Assumed: only the three totals, on screen.
- [ ] How long must the loan history be kept? May old loans ever be deleted?
  - From: `add-loan-history-and-reports`. Assumed: kept for ever; never deleted.
- [ ] Do you need to enter loans from before the system, for example from paper records?
  - From: `add-loan-history-and-reports`. Assumed: no; the history starts with the system.

## Other systems

- [ ] What does the loan system need from the collections catalogue? Only a work's number and title, or more, such as its value or location?
  - From: `add-loan-tracking-and-integrations`, `update-loan-approval`. Assumed: the list of works and their details, read only, including each work's value in euros.
- [ ] Should the loan system ever change the catalogue, for example to mark a work as out on loan?
  - From: `add-loan-tracking-and-integrations`. Assumed: no.
- [ ] What should the loan system and the accounting system tell each other? For example, fees, insurance costs or transport costs.
  - From: `add-loan-tracking-and-integrations`, `add-loan-insurance-and-fees`. Assumed: nothing yet; fees and costs are recorded only in the loan system.
- [ ] If the catalogue cannot be reached, should work on loans stop or carry on?
  - From: `add-loan-tracking-and-integrations`. Assumed: not defined.
