# Tasks

## 1. Spreadsheet import

- [ ] 1.1 Define the column layout of the import spreadsheet (design D1) and document it for registrar staff, and verify that a sample file in that layout loads
- [ ] 1.2 Load valid rows as imported loans and list rejected rows with their reasons (design D2), and verify with tests the scenarios of "Load loans from a spreadsheet"
- [ ] 1.3 Skip loans already in the system by work, borrower and dates (design D4), and verify with a test the scenario of "No duplicated loans"

## 2. Paper files

- [ ] 2.1 Let registrar staff enter a loan by hand and attach scans as its documents (design D5), and verify with a test the scenario of "Enter loans from paper files"

## 3. Imported loans in the rest of the system

- [ ] 3.1 Mark loans as imported and skip the rules for new requests (design D3), and verify with tests the scenarios of "Imported loans keep their original data"
- [ ] 3.2 Show works of imported current loans as on loan, and verify with a test the scenario of "Current loans update where works are"
- [ ] 3.3 Allow imports only to registrar staff, and verify with a test the scenario of "Only the registrar's office imports"

## 4. Integration

- [ ] 4.1 Load a spreadsheet with a past loan, a current loan, a duplicate and a row with an unknown barcode, and verify the counts, the rejected rows, the work location and the history

## Workflow follow-up

- Review real spreadsheets with the head of the registrar's office before implementation (design D1).
- Archive the change with `/openspec-archive-change` once it is reviewed, and commit the result.
