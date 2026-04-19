# Applied Machine Learning & Predictive Modelling 1 – HSLU

Group project for the module **Applied Machine Learning and Predictive Modelling 1** (MSCIDS_MPM02, Autumn 2025) at the Lucerne University of Applied Sciences and Arts (HSLU). Module grade: **C (5.0/6.0)**.

---

## Project: Predicting Hospital Length of Stay (LOS) in Switzerland

### Problem
How long a patient stays in hospital is one of the most operationally relevant variables in healthcare planning. This project builds predictive models for **Length of Stay (LOS)** using publicly available Swiss hospital data from the **Federal Statistical Office (BFS)**.

### Data
Two BFS datasets in `.px` format (PX-Web API standard used across Swiss federal statistics):
- `set1_age_sex_diagnosis.px` — inpatient cases by age, sex and diagnosis
- `set2_hospital_region_canton_age_sex.px` — cases by hospital type, region, canton, age and sex

Data was aggregated, cleaned, and split into training/test sets (`.rds` format for efficient R loading).

### Approach
Full ML pipeline implemented in **R + Quarto**:

1. **Exploratory Data Analysis** — distribution of LOS across diagnoses, cantons, age groups
2. **Feature Engineering** — aggregation of BFS categories, encoding of categorical variables
3. **Model Training & Comparison** — multiple approaches evaluated (see `analysis.qmd`):
   - Baseline (mean/median prediction)
   - Linear regression
   - Tree-based models
4. **Evaluation** — cross-validation, RMSE, MAE; results saved to `model_results/`
5. **Reporting** — fully reproducible Quarto report (`analysis.html`)

### Key learnings
- Working with Swiss federal data formats (PX-Web/`.px`) and BFS data structures
- Trade-offs between model complexity and interpretability in a public-sector context
- Reproducible research workflows with Quarto and R

---

## Structure

```
├── data/
│   ├── set1_age_sex_diagnosis.px          # Raw BFS data
│   ├── set2_hospital_region_canton_age_sex.px
│   ├── dataset_pred_LOS.rds               # Aggregated dataset
│   ├── dataset_pred_LOS_train.rds
│   └── dataset_pred_LOS_test.rds
├── model_results/                         # Saved model objects
├── analysis.qmd                           # Main analysis (Quarto)
├── konzept.qmd                            # Project concept
└── analysis.html                          # Rendered report
```

---

## Tech stack
`R` · `Quarto` · `tidyverse` · `tidymodels` · `ggplot2`

---

## About me
MSc Applied Information and Data Science, HSLU – Semester 3 (ongoing)  
→ [github.com/Andrin-Lehmann](https://github.com/Andrin-Lehmann)
