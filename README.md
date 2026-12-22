# Data Science & Agentic Coding Portfolio

A collection of data science, SQL, workflow automation, and agentic coding projects—including modernized, leak-free rebuilds of earlier freelance and analytical work.

## Repository Structure

### Agentic Coding (`Agentic_Coding/`)
Projects audited, rebuilt, and evaluated using agentic coding workflows:
* **`APD_Demo/`** — Modernized version of the APD batch analysis notebook (`APD_Demo.ipynb`) and synthetic Excel outputs (`Sup_Rep_BeRST_pilot_excel_SYNTHETIC_BatchAnalysis.xlsx`).
* **`Handling_Class_Imbalance/`** — Audit and leak-free rebuild of an imbalanced retention classification workflow (`RESPONSE`: 1.3125% positive rate). Replaces a leaked `v0.3` SMOTE baseline with 5-fold stratified CV, classification-appropriate feature ranking, imbalance-aware metrics (PR-AUC, ROC-AUC, Brier Score, Top-10% lift), and executive deliverables (`Q3_Retention_Recommendation_Memo.pdf`, `Q3_Retention_Model_Evaluation.xlsx`).

### Earlier Projects & Demos
* **`APD_Demo/`** — Original APD demonstration notebook, synthetic input dataset, and batch analysis Excel workbook.
* **`Freelance/`** — Original freelance SMOTE classification notebook (`FiverrJob_SMOTE.ipynb`).
* **`Tasks/`** — Standalone technical tasks in Python (`Task1Python.ipynb`) and PostgreSQL (`Task2PostgreSQL.sql`).
* **`n8n/`** — Workflow automation demo (`Demo.json`) and Glassdoor job/salary datasets used for data cleaning and EDA.

## Tools & Focus Areas
* **Languages & Libraries:** Python, SQL (PostgreSQL), Jupyter Notebooks
* **Modeling & Validation:** Imbalanced classification, leakage-free cross-validation, probability calibration, decile lift analysis
* **Workflows:** Agentic coding, automated grading/evaluation loops, n8n automation
