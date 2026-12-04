# AGENTS.md

## What this repo is
French academic corpus-analysis workspace (MYPRED): 13 papers on contrastive learning / graphs / semantic trajectories, processed PDF → Markdown → comparative analysis → XLSX. No app, no build system, no tests, no CI, no package manifest.

Pipeline: `Document/` (source PDFs) → `Document markdown/` (generated) → `analyse/` (hand-written analysis) → `tableau_comparatif.xlsx` (root).

## Running scripts (Python)
- Deps (`pymupdf`, `openpyxl`) are installed **only** in the Windows Store Python 3.10. Use `python3.10 <script>`. Plain `python`/`python3` resolve to MSYS2 mingw Python 3.12 with no deps → `ModuleNotFoundError`.
- Commands (run from repo root):
  - `python3.10 rename_pdfs.py` — renames PDFs after their first-page title. **Preview by default**; `--apply` to actually rename.
  - `python3.10 convert_pdfs_to_markdown.py [--only <substring>]` — `Document/**/*.pdf` → `Document markdown/`. Skips `GSITEM/`; PDFs under `Google scolar/` get output names prefixed `Google scolar - `.
  - `python3.10 _validate_md.py` — checks links, `#Lnn` anchors, row count, typos in `analyse/`.
  - `python3.10 analyse/md_to_xlsx.py` — regenerates root `tableau_comparatif.xlsx` from `analyse/tableau_comparatif.md`.
- `_validate_md.py` and `analyse/md_to_xlsx.py` hardcode `D:\Doss\Ecole\5ème\MYPRED` — they only work at this exact path.

## Critical rule: never casually regenerate `Document markdown/`
- `analyse/tableau_comparatif.md` and `analyse/fiches/*.md` contain ~1200 links to **exact line numbers** (`...file.md#L143`) inside `Document markdown/*.md`. Re-running the converter or editing those files shifts lines and silently invalidates every citation.
- After any change that could move lines: run `python3.10 _validate_md.py` and fix all `(2) Lien cassé` / `(3) Ancre hors limites` findings.

## Triage `_validate_md.py` output
- Pass signal: `DATA_ROWS: 13` and **no** `(2)`/`(3)` issues.
- Known stale check: `(1)` expects an 11-column header, but the table has 12 columns (both `tableau_comparatif.md` and `md_to_xlsx.py` use 12) — ignore, or update the `!= 11` constant if touching the validator.
- Known noise: `(4) ... 'scolar'` fires on every legitimate `Google scolar` path (hundreds of false positives).

## Conventions
- `Google scolar` (sic) is the real folder/file name — never "fix" it to "scholar"; links URL-encode it as `Google%20scolar%20-`.
- Table invariants: 12 columns, 13 data rows (rows start with `| [`). `md_to_xlsx.py` raises if a row's column count differs from the header.
- Analysis content and script output messages are French — keep French in `analyse/` files.
- Fiches are numbered `NN_slug.md` (01–13) in `analyse/fiches/`, one per table row.
- `GSITEM/` holds the G-SITM reference paper: excluded from conversion, linked from the tableau with `#page=N`.
- `Document/README.md` records the PDF rename mapping. Renaming PDFs requires re-converting them, which breaks line anchors — treat as a last resort.
- Workflow for analysis edits: edit `analyse/tableau_comparatif.md` + fiches → `python3.10 _validate_md.py` → `python3.10 analyse/md_to_xlsx.py`.
- `tableau_comparatif.xlsx` may be open in LibreOffice (root has `.~lock.tableau_comparatif.xlsx#`) — close it before regenerating.
