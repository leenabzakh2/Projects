# GDSC Drug Sensitivity Prediction — Clinical AI Pipeline

Predicting cancer cell line sensitivity to Camptothecin using machine learning and the GDSC dataset.

## Quick Start
1. Download the 4 GDSC data files from Kaggle
2. Open `GDSC_Clean_Pipeline.ipynb` in Google Colab or Jupyter
3. Upload the data files
4. Run all cells top to bottom

## Results
- Best model: Explainable Boosting Machine (EBM)
- AUC-ROC: 0.9114
- Accuracy: 82.99%
- Cross-validation AUC: 0.9123 ± 0.0170

## Key Technologies
- Python 3.12, scikit-learn, pandas
- SHAP for model explainability
- EBM (Microsoft) for interpretable boosting

## Files
- `GDSC_Clean_Pipeline.ipynb` — complete pipeline
- `report.pdf` — full project report (Q1–Q8)
- `README.md` — this file

## Author
Leen | Data Science & AI Student at Al Hussein Technical University

## License
MIT