# Capstone: Hotel Booking Analytics — Notebook Guide

This document describes **[`Capstone-Hotel-booking-Analytics.ipynb`](Capstone-Hotel-booking-Analytics.ipynb)** (Module 24): an end-to-end analysis of hotel reservation data with data cleaning, exploratory analysis, visualization, statistical checks, supervised learning, clustering, and written conclusions.

**Author:** Farhan Masood  


## Purpose

The notebook supports **business and analytics** questions on the **Hotel Booking Demand** dataset (Kaggle-style `hotel_bookings.csv`): who cancels, how **average daily rate (ADR)** varies, and how bookings fall into **segments**. It combines **pandas** workflows, **Matplotlib**, **Seaborn**, and **Plotly**, then trains **classification** and **regression** models plus **K-means** clustering, with a clear **evaluation metric** story (especially **ROC-AUC** for cancellation prediction).


## Data

| Item | Detail |
|------|--------|
| **File** | `Data/hotel_bookings.csv` (under this folder) |
| **Approximate size** | ~119k rows × 32 columns (after load; cleaning may reduce rows) |
| **Path resolution** | The first code cell looks for `Data/hotel_bookings.csv` relative to the current working directory, or `/Data/hotel_bookings.csv` if the kernel is run from the repository root. |

Place the CSV in **`/Data/`** or run Jupyter with working directory set to **`home-directory`**.


## Environment

Use **Python 3.10+** (3.12 is fine). Install dependencies:

```bash
pip install pandas numpy matplotlib seaborn plotly scikit-learn scipy
```

The notebook also references these ideas in the opening cells; `scikit-learn` powers pipelines, GridSearchCV, and clustering; `scipy` is used for inferential tests (chi-square, Mann–Whitney).


## How to run

1. Open **`Capstone-Hotel-booking-Analytics.ipynb`** in Jupyter, VS Code, or Cursor.
2. Select a Python kernel where the packages above are installed.
3. **Run all cells** from top to bottom (recommended the first time).
4. If outputs are large, use **Clear All Outputs** before sharing or submitting, then re-run only the sections you need.


## Notebook structure (outline)

The notebook is organized in labeled sections (A–N), including:

| Section | Topics |
|---------|--------|
| **A** | Capstone overview: classification, regression, demand, clustering, room-mismatch, anomaly ideas |
| **B** | Business understanding (revenue, staffing, cancellation risk) |
| **C** | High-level notebook outline |
| **D** | **Data cleaning:** duplicates, imputation, consistent `bookings` / `df_clean` style table |
| **E** | **Exploratory analysis:** schema, missing values, aggregates |
| **F–H** | **Visualizations:** Matplotlib (categorical + continuous), Seaborn (correlations, ADR by hotel), Plotly (monthly volume) |
| **I** | **Findings:** descriptive summary; inferential checks (e.g. association and group comparisons) |
| **J** | **Classification (cancellation):** logistic regression and random forest with **GridSearchCV**, **stratified CV**, **ROC-AUC** (primary) and **F1** at 0.5 (secondary) |
| **K** | **Three classification approaches:** logistic regression, random forest, **HistGradientBoostingClassifier** (with data-handling notes) |
| **L** | **Three regression approaches for ADR:** Ridge, **RandomForestRegressor**, **HistGradientBoostingRegressor** |
| **M** | **K-means** clustering: scaling, **silhouette**-based **k**, cluster profiles |
| **N** | **Conclusions and recommendations** for stakeholders and next steps |

Exact headings may vary slightly in the notebook; use the notebook’s table of contents or search for `##` headers.


## Modeling notes (short)

- **Cancellation (classification):** Primary metric emphasized is **ROC-AUC** (ranking quality across thresholds); **F1** at probability 0.5 is a secondary summary. Train/test or CV strategy is described in the modeling cells.
- **ADR (regression):** Typical metrics include **MAE / RMSE / R²**; invalid or zero ADR rows may be dropped as documented in the notebook.
- **Clustering:** **K-means** on scaled numeric features; **k** chosen using **silhouette score** over a small grid.

---

## Related files

- **`Data/hotel_bookings.csv`** — dataset used by the notebook  

## Tips

- Keep cell outputs **concise** for reports: avoid printing full DataFrames; use `.head()`, `.describe()`, and summaries.
- If **`deposit_type`** or other policy fields appear in experiments, interpret them with **domain** care (possible overlap with rate plans and cancellation rules).
- For reproducibility, note your **Python** and **library versions** when submitting.
