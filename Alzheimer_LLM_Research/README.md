# DSP5200 — Phase 1 abstract collection

All executable project Python is in `01_Data_Collection.ipynb`: all 13 requested sections plus offline tests. Supporting files are `.env.example`, `.gitignore`, `requirements.txt`, and the raw/processed data directories.

## Setup and execution

The initial workspace was empty. Python 3.14.4 is installed. Dependencies have been installed in `../.venv`; choose `../.venv/Scripts/python.exe` as your notebook kernel in a Jupyter-capable editor. On another machine, run `python -m pip install -r requirements.txt` in your chosen environment. A standalone JupyterLab interface is optional and installed separately.

Dependencies: requests, pandas, python-dotenv, openpyxl, matplotlib, ipykernel and tzdata. NumPy is installed transitively.

1. Copy `.env.example` to `.env` beside the notebook. Replace the placeholder with your own verified OpenAlex key. Never share or commit this file.
2. Run all cells with defaults first: live requests are disabled and offline tests use temporary directories.
3. In Section 3, keep PILOT_MODE=True and enable RUN_CONNECTION_TEST and RUN_COLLECTION. Rerun from the top.
4. Inspect pilot outputs in data/raw/pilot/ and data/processed/pilot/.
5. Set PILOT_MODE=False and rerun for the full collection. The end date uses the current Europe/Oslo date. Defaults retrieve at most 50 records per query and 300 total occurrences.
6. Open data/processed/research_dataset.xlsx. Edit only Screening_Status, Exclusion_Reason and Reviewer_Notes in Candidate_Papers. Save and close Excel.
7. Resolve all Pending decisions. Disable RUN_COLLECTION and RUN_CONNECTION_TEST; enable RUN_FINAL_EXPORT. Set REVIEW_DIRECTORY in Section 12 to the reviewed directory and execute Section 12.

For finalization in a fresh kernel, first run imports/configuration and function definitions in Sections 8 and 11–12. Keep the canonical candidate CSV beside the workbook. Final export preserves all Included papers, validates identifiers and abstracts, writes final_dataset.csv, updates only Final_Dataset and warns if the count differs from 100. Backups preserve the workbook and prior final CSV.

## Reruns and outputs

Collection creates raw openalex_query_01.json etc., candidate_papers.csv, research_dataset.xlsx and collection_summary.csv. The workbook contains Candidate_Papers, Final_Dataset, Collection_Summary and Data_Dictionary. Final_Dataset initially has headers only.

Matching raw pages are cached, including successful pages from interrupted runs. Processed exports refuse to overwrite existing files, protecting screening decisions. Choose new raw and processed directories for a new snapshot or changed queries. To regenerate processed exports from unchanged cached data, change only the processed directory. Never delete a reviewed workbook merely to rerun collection.

Raw archives record retrieval settings and original collection dates. Results use relevance ranking, not random sampling; seed 42 is reserved and does not make retrieval random.

## Official documentation

Verified 1 December 2026. docs.openalex.org redirects to the Help Center.

- [Authentication, limits and allowance](https://help.openalex.org/api/authentication/)
- [Search syntax](https://help.openalex.org/api/searching/)
- [Filters](https://help.openalex.org/api/filtering/)
- [Pagination](https://help.openalex.org/api/paging/)
- [Work attributes](https://help.openalex.org/data/works/attributes/)
- [Publication types](https://help.openalex.org/data/work-types/)

Implementation uses bearer authentication, Boolean title/abstract searches and cursor paging with a supported page-size ceiling of 100. It checks allowance and conservatively reserves each attempt against a configurable budget. Invalid credentials stop immediately. Keys and raw allowance responses are never displayed.

## Offline verification

Eight synthetic test groups cover reconstruction and malformed indexes; DOI normalization; duplicate detection, provenance, missing metadata and stable IDs; eligibility checks; missing-key blocking; simulated API failures and budgets; pagination/raw preservation/cache reuse; and CSV/Excel exports plus manual finalization.

Workbook checks verify four sheets, empty initial Final_Dataset, freeze panes, filters, screening dropdowns, literal text cells, long-abstract preservation in CSV, overwrite protection, final export and backups. Synthetic data remains in local variables and automatically deleted temporary directories, never research outputs. All notebook code cells are executed sequentially, with test results saved as explicitly offline outputs.

**Live API testing has not been performed. No actual publications have been collected.** Add your key and run the pilot next. Phase 2 is not implemented.

## Limitations and unresolved issues

No unresolved offline failures are known. Authentication and real API response compatibility remain unverified until the pilot. Changed allowance schemas stop collection rather than guessing.

Query overlap and eligibility checks can produce fewer than 200 candidates. OpenAlex coverage, English-only selection, query wording and capped relevance ranking introduce selection bias. Metadata and retraction flags may be incomplete. Abstracts contain authors' claims, not independently verified methods; missing methodological information is not evidence of poor practice.

Excel has a 32,767-character cell limit. Oversized text is explicitly abbreviated only in the workbook; raw JSON and CSV preserve the full abstract, and final export restores canonical metadata from CSV. Import CSV text fields as text in spreadsheet software. Author lists may be truncated with an explicit flag. Stable IDs rely on canonical source identifiers, which may change after future OpenAlex merges.
