## Why

The client wants to stop using paper files and spreadsheets and keep a history of every loan, including loans from before the system exists. She said she wants the system to digitize the current files and import past loans.

## What Changes

- Past loans from the current paper files and spreadsheets can be loaded into the system, with their dates and documents.

## Capabilities

### New Capabilities

- `data-import`: loading existing loans and their documents into the system.

### Modified Capabilities

None.

## Impact

Imported loans appear in the history and location views of `loan-history` and are protected by the rule that records cannot be deleted.

## Assumptions

- Only past and current loans are imported, because that is what the client asked for.

## Open Questions

- How many loans and documents are there, and in which formats (paper, spreadsheets, emails)?
- Who prepares the data and checks it after import?
- By when must the import be finished? The client mentioned a loan season starting in September.
