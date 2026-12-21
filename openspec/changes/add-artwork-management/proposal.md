# Proposal

## Why

The museum needs a reliable digital record of each artwork so staff can identify it, know where it is, and account for every loan without relying on disconnected notes.

## What Changes

- Add digital artwork records with barcode number, title, artist, and acquisition date.
- Add a current-location view and a process for recording location changes when artwork is shipped or returned.
- Retain the history of every artwork loan, including the borrowing institution, loan period, and recorded shipment and return events.

## Capabilities

### New Capabilities

- `artwork-registration`: Create and maintain digital records for museum artworks.
- `artwork-location`: View the current location of an artwork and update it when it moves.
- `artwork-loan-history`: Preserve the history of artwork loans and location changes.

### Modified Capabilities

- None.

## Impact

This is a greenfield change with no existing implementation or API dependencies. It will require persistence for artwork records and location/loan history, plus user workflows for record maintenance and movement updates.
