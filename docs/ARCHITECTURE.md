# Architecture

Tally is a static application with no backend. It ships plain ES modules and CSS, so hosting can remain on a free static tier with zero runtime dependency or model cost.

- `dist/core.js`: CSV parser, English/Chinese aliases, normalization, integer-cent amounts, exact duplicate matching, deterministic calculations, safe CSV export, backup validation, and deterministic fictional sample generation.
- `dist/db.js`: IndexedDB access; each archive save is one read/write transaction. The UI updates its in-memory archive only after the transaction commits.
- `dist/app.js`: interface, localization, filtering, import mapping and review, editing, drilldowns, download and restore.
- `dist/style.css`: responsive visual system and reduced-motion support.
- `scripts/serve.mjs`: dependency-free local server.

## Record flow

Original decoded file → parsed rows → user-confirmed mapping → validated records → duplicate detection → review → atomic IndexedDB save → deterministic derived reports.

A record retains its original row, import ID, source, platform order ID, original status, normalized fields, and user note. Original files are separate import entries. Invalid rows stay in the original file but are omitted from normalized records. Import metadata includes skipped and duplicate counts. Imports that add zero records are not saved.

Amounts and refunds are integer hundredths of the currency. Net is zero for cancelled purchases, otherwise amount minus refund. A purchase means one imported non-cancelled record, not necessarily one distinct platform order. Reports select one currency before summing. There is no exchange-rate conversion.

## Safety and resilience

All user-controlled text is HTML-escaped. Text uses native inputs; CSV export quotes fields and prefixes formula-like text with an apostrophe to reduce spreadsheet formula injection. Content Security Policy limits scripts, fonts, images, and connections to self (images allow data URLs). There is no dynamic script execution or remote content injection.

Backup restore validates format/version, field types, dates, numeric bounds, enums, and unique record IDs before asking for replacement confirmation. Original file text is never executed. Storage failures produce visible errors and do not claim successful persistence. A full archive deletion writes an empty archive transaction; exported backups remain on the user's filesystem and must be deleted by the user if desired.

This first release uses a single archive snapshot and is intended for one active editing tab. It does not merge concurrent-tab edits. For much larger archives, migrate to per-record object stores, indexed queries, a worker-based parser, and explicit conflict handling.
