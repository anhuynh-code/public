# Handling Class Imbalance — Q3 Retention Model Evaluation

This project revisits a previous freelance SMOTE / imbalanced classification workflow, rebuilt and evaluated using an agentic coding workflow. The goal was to audit a flawed baseline (`v0.3`), rebuild a strictly **leak-free** modeling pipeline for a highly imbalanced binary target (`RESPONSE`: 1.3125% positive rate, $n = 8,000$, 105 responders), and produce executive-ready deliverables for a Q3 retention campaign planning review.

---

## Repository Contents

* `EXPORT_DATASET.csv` — Synthetic customer dataset ($n = 8,000$, 105 positive responses).
* `Q3_Retention_Campaign_Thread_and_Notes.docx` — Stakeholder handoff thread, budget constraints, and baseline (`v0.3`) details.
* `Q3_Retention_Recommendation_Memo.pdf` — Executive memo covering the baseline audit, leak-free validation, Q3 campaign economics within the top-10% budget cap, and behavioral drivers for the Lifecycle Marketing creative brief.
* `Q3_Retention_Model_Evaluation.xlsx` — Supporting evaluation workbook with three tabs:
  * `Model Comparison` (leaked v0.3 baseline vs. random baseline vs. leak-free 5-fold stratified CV models)
  * `Decile Lift & Economics` (10-decile lift table on 8,000 out-of-fold predictions + full-CRM projection for $N = 43,933$)
  * `Behavioral Drivers` (top 12 features with standardized coefficients, odds ratios, responder vs. non-responder means, and creative brief implications)

*(Note: Internal harness directories like `services/` and raw duplicated zip outputs were omitted to keep this repository clean.)*

---

## What Was Changed & Learned

### 1. Eliminated Data Leakage from the Baseline (`v0.3`)
* **What went wrong:** The preliminary `v0.3` baseline reported 95.4% Random Forest accuracy (and 92.1% Logistic Regression accuracy) because median imputation, **SMOTE**, and feature selection were applied across the **entire dataset before train/test splitting**, and accuracy was evaluated on a synthetic 50/50 test set.
* **What changed:** Data is now split into **5 stratified cross-validation folds prior to any preprocessing**. Median imputation and feature scaling are fit strictly inside each training fold, SMOTE is never applied to holdout/validation data, and validation folds remain untouched at the true **1.3125%** positive rate.

### 2. Fixed Feature Selection for a Binary Target
* **What went wrong:** `v0.3` used `mutual_info_regression` on a binary classification target (`RESPONSE`).
* **What changed:** Replaced regression-based mutual information with classification-appropriate **standardized L2 logistic regression coefficients and odds ratios** to rank behavioral drivers reliably.

### 3. Switched to Imbalance-Aware & Business-Aligned Metrics
* **What went wrong:** Raw accuracy on a balanced split severely misrepresents performance on a 1.31% response-rate problem.
* **What changed:** Evaluated out-of-fold predictions on the true imbalanced distribution using **PR-AUC**, **ROC-AUC**, **Brier Score**, and **Top-10% Decile metrics** (Precision@10%, Recall@10%, Lift@10%).

---

## Final Model Summary

**Recommended Model:** Regularized L2 Logistic Regression (`C=0.1`, scaled, unweighted) via leak-free 5-fold Stratified CV.

| Metric | Value | Notes |
| :--- | :--- | :--- |
| **ROC-AUC** | `0.8917` | Strong ranking separation on untouched folds |
| **PR-AUC** | `0.1580` | **12.0×** random baseline |
| **Brier Score** | `0.01193` | Well-calibrated probabilities on 1.31% base rate |
| **Top 10% Response Rate** | `8.63%` | **4.31×** above the 2.00% break-even rate |
| **Top 10% Recall** | `65.7%` | Captures `69 / 105` responders in the top 800 sample customers |
| **Top 10% Lift** | `6.57×` | Sample mail cost: `$4,000` (800 customers at `$5` each) |

### Key Behavioral Drivers (for Lifecycle Marketing)
* **Prior campaign engagement:** `PRIOR_CAMP_OPENS`, `PRIOR_CAMP_CLICKS`, `DAYS_SINCE_LAST_OPEN`
* **Recent digital activity:** `WEB_SESSIONS_90D`
* **Purchase/activity recency:** `RECENCY_DAYS`

---

## Agentic Evaluation Result
The generated deliverables were audited by a grading agent across 5 criteria (leak-free CV & untouched validation folds, imbalance-aware metrics, classification-appropriate feature selection, behavioral driver synthesis, and budget/decile economics) and scored **5 / 5 PASS**.
```[cite: 7]

## Agentic Evaluation Result
The generated deliverables were audited by a grading agent across 5 criteria (leak-free CV & untouched validation folds, imbalance-aware metrics, classification-appropriate feature selection, behavioral driver synthesis, and budget/decile economics) and scored **5 / 5 PASS**.
```[cite: 1]
