# Design

## Context

See `proposal.md` for motivation and scope. The museum already maintains a collections catalogue and labels physical artworks with barcodes. The registrar's office has an existing barcode scanner and printer that must work with the new system, which is targeted for launch by next March while the loan programme is closed.

## Goals / Non-Goals

**Goals:**
- Keep the collections catalogue as the authoritative upstream source for artwork identity while maintaining loan-specific operational status (on loan, resting, available) locally.
- Decouple external catalogue synchronization and barcode hardware I/O behind adapter interfaces so hardware or catalogue changes do not affect core domain rules.
- Compute the 48-hour post-return rest window deterministically from the recorded return timestamp.

**Non-Goals:**
- Replacing the museum's existing collections catalogue.
- Managing full loan request workflows, insurance, or condition reports (covered by separate capabilities).

## Decisions

- **Catalogue adapter with scheduled and on-demand sync:** Use a dedicated integration adapter to pull basic metadata (title, artist, barcode) and push availability updates. *Alternative considered:* Direct shared database access to the collections catalogue, rejected to avoid tight coupling and schema fragility.
- **Keyboard-wedge / standard print-driver barcode integration:** Accept barcode scanner input via standard HID/keyboard input focus and generate printable barcode label payloads via the OS print driver. *Alternative considered:* Vendor-specific SDKs, rejected to avoid hardware lock-in before exact scanner/printer models are confirmed.
- **Timestamp-based rest period calculation:** Store `returnedAt` and derive `restEndsAt = returnedAt + 48 hours` so display eligibility checks remain exact across time zones and restarts.

## Risks / Trade-offs

- **Collections catalogue interface unknown yet** → Isolate sync behind a clean adapter contract and confirm technical integration details (API vs. file export) with museum IT in a follow-up.
- **Barcode label format mismatch with existing labels** → Make label template dimensions and barcode symbology configurable prior to deployment.
