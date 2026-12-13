# Statistical Analysis Workflow

This folder contains the reproducible Jupyter notebooks and exported outputs for the study **"Awareness, Disposal Practices, and Readiness for Digital E-Waste Solutions among University Students in Addis Ababa, Ethiopia"** (`N = 107` valid undergraduate responses).

## Notebooks (Execution Sequence)

Run the notebooks sequentially from inside `analysis/`:

1. [`data_screening_and_quality_audit.ipynb`](data_screening_and_quality_audit.ipynb) — Verifies the screening of raw responses (`110` submissions → `3` exclusions → `107` valid cases), institution standardization, derived variables, and data-quality diagnostics.
2. [`participant_demographics_and_device_ownership.ipynb`](participant_demographics_and_device_ownership.ipynb) — Summarizes participant demographic characteristics (`Gender`, `Year_of_Study`, `Field_of_Study`, `Institution`) alongside phone replacement intervals and retained unused devices.
3. [`ewaste_awareness_and_disposal_analysis.ipynb`](ewaste_awareness_and_disposal_analysis.ipynb) — Addresses **Research Question 1** with descriptive distributions for e-waste term familiarity, item-level recognition, hazard and recycling awareness, last device disposal (separately reporting the `n = 7` students with no prior old device), and storage reasons.
4. [`technology_acceptance_reliability_and_preferences.ipynb`](technology_acceptance_reliability_and_preferences.ipynb) — Evaluates Likert-scale item distributions, internal consistency reliability (`Cronbach's alpha` and 2-item Spearman-Brown reliability for Behavioral Intention), composite scores (`EA_Mean`, `PU_Mean`, `PEOU_Mean`, `BI_Mean`), adoption motivators, and platform format preferences.
5. [`adoption_intention_correlation_and_regression.ipynb`](adoption_intention_correlation_and_regression.ipynb) — Addresses **Research Question 2** via Pearson and Spearman correlations, multiple linear regression predicting Behavioral Intention from Perceived Usefulness, Perceived Ease of Use, and Environmental Awareness, assumption and influence diagnostics (VIF, Shapiro-Wilk, Breusch-Pagan, Cook's distance, HC3 robust standard errors, sensitivity regressions), and exploratory subgroup comparisons with Holm adjustment.

## Output Layout

- `tables/` — Exported `.csv` statistical tables and `summary_metrics_*.json` summaries.
- `figures/` — High-resolution (300 dpi) `.png` charts named by topic.
- [`statistical_analysis_summary.docx`](statistical_analysis_summary.docx) — Concise narrative summary of findings and methodological notes for report drafting.

## Reproducing the Analysis

With `pandas`, `numpy`, `scipy`, `statsmodels`, `matplotlib`, `python-docx`, `nbformat`, `nbconvert`, and `ipykernel` installed, run from `project/analysis/`:

```bash
python -m jupyter nbconvert --to notebook --execute --inplace data_screening_and_quality_audit.ipynb participant_demographics_and_device_ownership.ipynb ewaste_awareness_and_disposal_analysis.ipynb technology_acceptance_reliability_and_preferences.ipynb adoption_intention_correlation_and_regression.ipynb
```
