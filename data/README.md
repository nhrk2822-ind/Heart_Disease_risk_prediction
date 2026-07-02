# Dataset

This project uses the **UCI Heart Disease Dataset** (Cleveland subset).

The notebook automatically downloads it from the UCI Machine Learning Repository at runtime:

```
https://archive.ics.uci.edu/ml/machine-learning-databases/heart-disease/processed.cleveland.data
```

If you'd rather use a local copy (e.g. no internet access, or you prefer the Kaggle version):

1. Download the CSV from one of these sources:
   - UCI: https://archive.ics.uci.edu/dataset/45/heart+disease
   - Kaggle: https://www.kaggle.com/datasets/redwankarimsony/heart-disease-data
2. Save it as `data/heart.csv` in this folder.
3. Re-run the notebook — it will detect and use the local file automatically.

If neither the download nor a local file is available, the notebook falls back to a
**synthetic dataset** with the same 13 columns and realistic value ranges, so the analysis
still runs end-to-end for demonstration purposes.

## Columns

| Column | Description |
|---|---|
| age | Age in years |
| sex | 1 = male, 0 = female |
| cp | Chest pain type (0-3) |
| trestbps | Resting blood pressure (mm Hg) |
| chol | Serum cholesterol (mg/dl) |
| fbs | Fasting blood sugar > 120 mg/dl (1 = true) |
| restecg | Resting ECG results (0-2) |
| thalach | Maximum heart rate achieved |
| exang | Exercise-induced angina (1 = yes) |
| oldpeak | ST depression induced by exercise |
| slope | Slope of the peak exercise ST segment |
| ca | Number of major vessels colored by fluoroscopy (0-3) |
| thal | Thalassemia (3 = normal, 6 = fixed defect, 7 = reversible defect) |
| target | 1 = heart disease present, 0 = no heart disease |
