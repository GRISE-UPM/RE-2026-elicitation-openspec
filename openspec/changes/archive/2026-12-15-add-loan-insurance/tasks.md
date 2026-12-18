# Tasks

## 1. Insurance Valuation & Rules

- [ ] 1.1 Implement borrower-declared insured value storage, validation, and €10,000 exemption evaluation; verify unit tests cover <€10,000, exactly €10,000, >€10,000, and invalid input.
- [ ] 1.2 Implement nail-to-nail coverage date validation including re-validation on loan extensions; verify unit tests cover compliant coverage, start/end gaps, and extended return dates.

## 2. Certificate Tracking & Beneficiary Verification

- [ ] 2.1 Implement insurance certificate upload/recording, lending-museum beneficiary check, and 7-day post-arrival overdue alerting; verify unit tests cover timely valid certificate, missing beneficiary rejection, and overdue alert after 7 days.

## 3. Accounting Integration

- [ ] 3.1 Implement accounting system sync adapter with failure retry/warning; verify integration tests cover sync on approval/update and graceful failure handling.

## Workflow follow-up

- Validate the change strictly with `openspec validate add-loan-insurance --strict`.
- Archive the change once proposal and specification review is complete.
