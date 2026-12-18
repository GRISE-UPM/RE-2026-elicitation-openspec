# Tasks

## 1. Approval Authorities

- [ ] 1.1 Record registrar-head approval on each loan and verify every approved loan has that approval.
- [ ] 1.2 Record artwork value in euros and verify director approval is required only when value is greater than 100000 euros.
- [ ] 1.3 Verify a loan remains unapproved when the registrar head or, for a high-value work, the director has not approved it.

## 2. Duration Validation

- [ ] 2.1 Implement a six-calendar-month maximum and verify durations of six months or less pass.
- [ ] 2.2 Add boundary test cases and verify durations exceeding six months fail.

## 3. Integration Verification

- [ ] 3.1 Cover the combined approval scenarios and verify no loan can pass without both required authorities and an acceptable duration.
- [ ] 3.2 Run project tests and strict OpenSpec validation and verify the approval behavior and specifications pass.
