# Group Work — Applied Machine Learning and Predictive Modelling 1

## Short description
Small team project for MPM02 (Applied Machine Learning and Predictive Modelling 1). Implements data processing, model training and evaluation.

## Project structure 
- `data`/
    - `set1_age_sex_diagnosis.px`                 - original raw data 
    - `set2_hospital_region_canton_age_sex.px`     - original raw data 
    - `dataset_pred_LOS.rds`                       - aggreagted data (to speed up compiling)
    - `dataset_pred_LOS_train.rds`                 - aggreagted data split up for model training
    - `dataset_pred_LOS_test.rds`                  - aggreagted data split up for model testing
    - other files                                - saved intermediate or processed data
- `model_results`/            
    - ...                                        - Models saved (to speed up compiling)
- `analysis.qmd`                                   - Main analysis file (Quarto format)
- `analysis.html`                                  - Final report rendered
