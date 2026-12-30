# Apps Script Drive Renamer & Deduplicator

A collection of **Google Apps Script (`.gs`)** utilities for standardizing Google Drive file and folder names against a master spreadsheet, as well as automatically cleaning up duplicates.

> **Security Note:** This repository does not include Google Sheets URLs/IDs, Google Drive URLs/IDs, or specific region names. All configuration values use placeholders in `config/config.example.gs`.

## Target Naming Convention

```text
NO_TYPE_LVL1_LVL2_LVL3_LVL4_LVL5.<ext>
- `NO`: Sequence number or entry ID from the master spreadsheet.
- `TYPE`: Document category (e.g., `RAB` or `GAMBAR`).
- `LVL1–LVL5`: Location or unit hierarchy from the spreadsheet.
- Original file extensions (`.xlsx`, `.pdf`, etc.) are preserved.

## Key Features

- **Revision Priority:** If a revision column (`REV`) or revision link is populated, the script only processes the revised version and skips older versions.
- **Tiered Matching:** Supports matching via Drive ID, exact name, character/prefix normalization (such as `Copy of `), and token-scoring fallback (in the V2 variant).
- **Conflict Detection (`MULTI-DUSUN`):** Logs a warning in the **Execution log** when a single file or folder matches more than one row in the spreadsheet.
- **Formula Error Filtering:** Ignores spreadsheet cells containing `#REF!`, `#VALUE!`, `#N/A`, `#ERROR`, or `#NAME?`.
- **Preview Mode (Dry-Run):** Available in the deduplication scripts and the V2 renamer before renaming or moving files to Trash.
