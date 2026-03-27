# Early Sepsis Prediction: Preliminary Experiment

## Overview
This repository contains a preliminary experimental approach for early sepsis prediction using MIMIC-IV data, prepared for PhD supervision consideration with Professor Rytis Maskeliūnas at Kaunas University of Technology.

## Methodology
- **Model**: XGBoost with class weighting (based on findings from Master's thesis on financial fraud detection)
- **Features**: Vitals, demographics, and comorbidities only (45 features total)
- **Imbalance Handling**: Class weighting (scale_pos_weight = 5.67)
- **Evaluation**: F2-Score, AUPRC (avoiding ROC-AUC trap)
- **Missing Data**: Median imputation

## Key Results
| Metric | Value |
|--------|-------|
| F2-Score | 0.9341 |
| AUPRC | 0.9795 |
| ROC-AUC | 0.9937 |
| Recall | 0.9267 |
| Precision | 0.9653 |

## Data Leakage Prevention
Removed post-diagnosis features that would cause unrealistic performance:
- `pao2_fio2_ratio` (correlation -0.99 with sepsis label)
- `creatinine`, `lactate_mmol` (post-sepsis biomarkers)
- Clinical scores: SOFA, APACHE-IV, qSOFA, SIRS criteria
- Treatment indicators: vasopressors, mechanical ventilation, antibiotics

## Top Predictive Features (SHAP Analysis)
- respiratory_rate_mean
- spo2_mean
- temp_celsius_mean
- hr_mean
- temp_celsius_min
- temp_celsius_max
- spo2_max
- hr_max
- sbp_mean
- respiratory_rate_min

## Requirements
```
xgboost>=1.5.0
shap>=0.40.0
scikit-learn>=1.0.0
pandas>=1.3.0
numpy>=1.21.0
matplotlib>=3.4.0
joblib>=1.1.0
```

## Usage
1. Clone this repository
2. Install requirements: `pip install -r requirements.txt`
3. Run `sepsis_prediction_notebook.ipynb` for complete analysis

## Repository Structure
```
sepsis-pilot/
├── sepsis_prediction_notebook.ipynb   # Complete analysis notebook
├── sepsis_xgboost_final.pkl            # Trained model
├── features_used.txt                   # List of features
├── metrics.json                        # Performance metrics
├── shap_summary.png                    # SHAP feature impact plot
├── shap_bar.png                        # SHAP feature importance bar plot
├── requirements.txt                    # Dependencies
└── README.md                           # This file
```

## Connection to PhD Research
This pilot demonstrates capability in:
1. Handling imbalanced clinical data (sepsis rate 15.0%)
2. Implementing XGBoost with class weighting
3. Avoiding ROC-AUC trap with proper metrics (F2, AUPRC)
4. Generating SHAP explanations for clinical interpretability
5. Preventing data leakage in predictive modeling

## Author
**Mohammed Bashiru Hassan Iddrisu**
MSc Candidate, Data Science
National University of Science and Technology "MISIS", Moscow
GitHub: hasanpositive

## References
- Master's Thesis: "A Hybrid Machine Learning Framework for Enhanced Financial Fraud Detection" (2026)
- MIMIC-IV Dataset: Johnson et al., 2024
- Sepsis-3 Definition: Singer et al., JAMA 2016