# Questions for interview 2

Points that interview 1 left unclear, and assumptions the specs make. Ask Elena in everyday words. Tick a question when it is answered and update the specs.

Each question says the change it comes from and what the specs assume now.

## People and roles

- [ ] Do borrowers enter their requests themselves, or does your office enter them for the borrower?
  - From: all changes. Assumed: borrowers do not use the system; the registrar's office records their requests, extension requests and damage reports.
- [ ] Who sends works out, records returns and puts works on display? Any member of staff, or specific people?
  - From: `add-loan-return-and-condition`. Assumed: any museum staff member.
- [ ] If you are away, can someone else approve or reject a loan?
  - From: `add-loan-requests`. Assumed: no, only the head of the registrar's office.
- [ ] Which committee decides extensions? Who sits on it? Are you on it?
  - From: `add-loan-extensions`. Assumed: some users are marked as committee members.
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
  - From: `add-users-and-documents`. Assumed: any file.
- [ ] Should anyone be kept from seeing some documents?
  - From: `add-users-and-documents`. Assumed: every user can see every document.
- [ ] Can a document be removed or replaced? By whom?
  - From: `add-users-and-documents`. Assumed: no; documents can only be added.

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
  - From: interview 1 (Elena listed them as loan steps). Assumed: mentioned but not detailed; no requirement written yet.
- [ ] Do you charge the borrower any fees?
  - From: not discussed. Assumed: no requirement written.

## Extensions

- [ ] Can a borrower ask for an extension after the return date has passed?
  - From: `add-loan-extensions`. In interview 1 Elena said yes, then no, then said thirty days before the return date. Assumed: at least thirty days before.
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
  - From: `add-loan-return-and-condition`. Assumed: the finding is recorded; nothing more.
- [ ] Must the conservator check a returned work before it can go on display?
  - From: `add-loan-return-and-condition`. Assumed: no; only the forty-eight hours' rest blocks display.

## Returns

- [ ] What happens if a work comes back after its return date?
  - From: `add-loan-return-and-condition`. Assumed: nothing; the return is recorded.
- [ ] Does the forty-eight hours' rest also apply to works going into storage, or only to display?
  - From: `add-loan-return-and-condition`. Assumed: only display.
- [ ] Do you track a work while it travels, or only when it leaves and when it comes back?
  - From: `add-loan-return-and-condition`. Assumed: only leaving and coming back.

## Tracking

- [ ] Inside the museum, do you need to know where a work is (which room, on display or in storage)?
  - From: `add-loan-tracking-and-integrations`. Assumed: only "at the museum" or "out on loan at" a borrower.
- [ ] When a loan has several works, is the loan "out" when the first work leaves, or when all have left? "Back" when all have returned?
  - From: `add-loan-tracking-and-integrations`. Assumed: out when the first leaves; back when all have returned.
- [ ] Which loan states do you use day to day? Are there others, such as "cancelled" or "in preparation"?
  - From: `add-loan-tracking-and-integrations`. Assumed: pending a decision, approved, rejected, out on loan, returned.

## Other systems

- [ ] What does the loan system need from the collections catalogue? Only a work's number and title, or more, such as its value or location?
  - From: `add-loan-tracking-and-integrations`. Assumed: the list of works and their details, read only.
- [ ] Should the loan system ever change the catalogue, for example to mark a work as out on loan?
  - From: `add-loan-tracking-and-integrations`. Assumed: no.
- [ ] What should the loan system and the accounting system tell each other? For example, fees, insurance costs or transport costs.
  - From: `add-loan-tracking-and-integrations`. Assumed: nothing yet; no requirement written.
- [ ] If the catalogue cannot be reached, should work on loans stop or carry on?
  - From: `add-loan-tracking-and-integrations`. Assumed: not defined.
