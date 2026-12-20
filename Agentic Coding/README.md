# Agentic Coding — APD Demo Refactor

This folder showcases a refactored version of the **APD Demo** batch analysis pipeline built using an **agentic coding and test-driven verification workflow**. The original implementation in [`../APD Demo/`](../APD%20Demo/) is intentionally left untouched so visitors can compare the baseline and refactored versions side by side.

## Why This Folder Exists

Rather than treating AI as a copy-paste snippet generator, this directory demonstrates a structured, production-minded agentic engineering loop:

- **Specification & Planning:** Translating legacy notebook behavior and edge cases into clear, verifiable requirements.
- **Automated Test Harness:** Running a **68-test `pytest` suite** covering static notebook checks, unit behavior (`analyze_roi_signal`), edge cases, and end-to-end execution.
- **Human-in-the-Loop Debugging:** Reviewing agent-generated code, catching subtle contract mismatches via test tracebacks, and applying targeted patches until 100% of checks pass.
- **Git Discipline:** Isolating changes on a feature branch (`refactor/apd-demo-cleanup`), verifying locally, and merging cleanly via Pull Request without overwriting original portfolio work.

## What Changed in This Version

| Area | Improvement |
| --- | --- |
| **QC Tracking & Output** | Added structured `qc_records` collection and exported a dedicated **`QC_Stats`** sheet alongside `Summary` and `Mean_Values` in the generated Excel workbook. |
| **Sample Name Parsing** | Fixed header parsing to read sample names from cell **`A2`** (`nrows=2`, `iloc[1, 0]`) instead of `A1`, and enforced case-sensitive `.nd2` suffix stripping so uppercase **`.ND2`** labels are preserved. |
| **Signal & Metric Accuracy** | Aligned `repol90_level` directly with `lvl90` during off-grid interpolation and ensured consistent plot storage in the `plots` list. |
| **Robustness & Sorting** | Standardized ROI/sample sorting and eliminated fragile global-state dependencies inside analysis functions. |
| **Verification** | Verified **68/68 tests passing** (`pytest`) against the full notebook pipeline. |

## Contents

- `APD_Demo.ipynb` — Refactored, test-verified batch analysis notebook.
- `Sup_Rep_BeRST_pilot_excel_SYNTHETIC_BatchAnalysis.xlsx` — Updated Excel output workbook generated from the refactored pipeline.

## Original Baseline

See [`../APD Demo/`](../APD%20Demo/) for the original implementation and synthetic input dataset.
