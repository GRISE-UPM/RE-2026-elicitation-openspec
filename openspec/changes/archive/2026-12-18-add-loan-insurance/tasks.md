# Tasks

## 1. Insurance Eligibility

- [ ] 1.1 Record the approved artwork's value in euros and verify values below 10000 euros are exempt from insurance.
- [ ] 1.2 Verify works worth exactly 10000 euros and above require insurance.
- [ ] 1.3 Verify missing artwork values cannot produce a valid insurance exemption and are handled as requiring confirmation.

## 2. Coverage Period

- [ ] 2.1 Record the gallery-departure event and verify it starts insurance coverage for works requiring insurance.
- [ ] 2.2 Keep coverage active while the work is away and verify it continues through transport and exhibition.
- [ ] 2.3 Record the return-to-wall event and verify it ends coverage after the work is back on its wall.

## 3. Integration Verification

- [ ] 3.1 Cover the threshold and coverage-boundary scenarios together and verify exempt low-value works do not require insurance while higher-value works retain continuous cover.
- [ ] 3.2 Run project tests and strict OpenSpec validation and verify the insurance behavior and specifications pass.
