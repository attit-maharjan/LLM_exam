# DSP5200 — Phase 1 abstract collection

All executable project Python is in `01_Data_Collection.ipynb`: all 13 requested sections plus offline tests. Supporting files are `.env.example`, `.gitignore`, `requirements.txt`, and the raw/processed data directories.

## Setup and execution

From the repository root, create a Python virtual environment and install the notebook dependencies. For example, on Windows with Python 3.13:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r .\Alzheimer_LLM_Research\requirements.txt
```

Open `Alzheimer_LLM_Research/01_Data_Collection.ipynb` in a Jupyter-capable editor and select `.venv/Scripts/python.exe` from the repository root as the kernel. A standalone JupyterLab interface is optional and can be installed separately.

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

Matching raw pages are cached, including successful pages from interrupted runs. To reuse a cache on a later day, set `CONFIG["end_date"]` in Section 3 to the original end date. The raw JSON records it in `configuration.filter` as `to_publication_date`. Processed exports refuse to overwrite existing files, protecting screening decisions. Choose new raw and processed directories for a new snapshot or changed queries. To regenerate processed exports from unchanged cached data, change only the processed directory. Never delete a reviewed workbook merely to rerun collection.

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

## Live pilot verification

On 2 December 2026, the authenticated pilot retrieved three records per query across all six searches. All 18 records were unique and passed automated eligibility checks. The run wrote six raw JSON archives, the candidate and summary CSVs, and the screening workbook with all 18 decisions set to `Pending`.

## Candidate collection for the 80–100 paper target

On 2 December 2026, the non-pilot run used `papers_per_search = 17` and `max_candidates = 100`. It retrieved 100 records across six searches and removed four duplicates, leaving 96 papers with usable abstracts that passed automated eligibility checks. Raw responses are in `data/raw/` and the candidate CSV, summary CSV, and screening workbook are in `data/processed/`. All 96 candidates are marked `Pending`. Manual screening and Phase 2 are pending.

To reuse this run's raw cache, use those settings with `PILOT_MODE = False` and set `CONFIG["end_date"]` to `"2026-12-02"`.

## Limitations and unresolved issues

The pilot used one page per search. The offline tests simulate following a second-page cursor. Collection stops if the allowance response schema changes.

Query overlap and eligibility checks can produce fewer than 200 candidates. OpenAlex coverage, English-only selection, query wording and capped relevance ranking introduce selection bias. Metadata and retraction flags may be incomplete. Abstracts contain authors' claims, not independently verified methods; missing methodological information is not evidence of poor practice.

Excel has a 32,767-character cell limit. Oversized text is explicitly abbreviated only in the workbook; raw JSON and CSV preserve the full abstract, and final export restores canonical metadata from CSV. Import CSV text fields as text in spreadsheet software. Author lists may be truncated with an explicit flag. Stable IDs rely on canonical source identifiers, which may change after future OpenAlex merges.
