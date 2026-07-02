# ❤️ Heart Disease Risk Assessment — Decision Trees & Random Forests

A machine learning project that predicts the presence of heart disease from patient medical
attributes using **Decision Tree** and **Random Forest** classifiers, with an emphasis on
model interpretability through **feature importance** analysis.

This project was built to reinforce core ML concepts: tree-based models, ensemble methods,
classification evaluation metrics, and feature importance interpretation.

---

## 📌 Project Overview

| | |
|---|---|
| **Task** | Binary classification (heart disease present / absent) |
| **Dataset** | UCI Heart Disease Dataset (Cleveland subset), 13 features |
| **Models** | Decision Tree, Random Forest |
| **Key techniques** | Tree visualization, single-tree vs. ensemble comparison, feature importance |

## 🎯 Goal

Build classification models to predict the presence of heart disease and identify the most
significant medical/demographic features contributing to that prediction.

## 📂 Project Structure

```
heart-disease-risk-assessment/
├── README.md                      ← you are here
├── requirements.txt                ← Python dependencies
├── LICENSE
├── .gitignore
├── data/
│   └── README.md                   ← dataset source & download instructions
├── notebooks/
│   └── heart_disease_risk_assessment.ipynb   ← main analysis notebook
└── images/                          ← (optional) exported plots
```

## 📊 Dataset

The **UCI Heart Disease Dataset** contains 13 medical and demographic features — age, sex,
chest pain type, resting blood pressure, cholesterol, max heart rate, and more — along with a
target label indicating the presence of heart disease. See [`data/README.md`](data/README.md)
for column definitions and download instructions.

The notebook downloads the dataset automatically at runtime. If no internet connection is
available, it falls back to a synthetic dataset with the same schema so the notebook still
runs end-to-end.

## 🧠 Methodology

1. **Data loading & cleaning** — handle missing values, binarize the multi-class target
2. **Exploratory Data Analysis (EDA)** — class balance, correlation heatmap, feature distributions
3. **Decision Tree** — train a depth-limited tree, visualize its decision-making process
4. **Random Forest** — train an ensemble of 200 trees for improved accuracy and robustness
5. **Model comparison** — accuracy, precision, recall, F1-score, ROC-AUC for both models
6. **Feature importance** — extract and plot the Random Forest's most influential features

## 🚀 Getting Started

### 1. Clone the repository
```bash
git clone https://github.com/<your-username>/heart-disease-risk-assessment.git
cd heart-disease-risk-assessment
```

### 2. Create a virtual environment (recommended)
```bash
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate
```

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

### 4. Launch the notebook
```bash
jupyter notebook notebooks/heart_disease_risk_assessment.ipynb
```

Run all cells top to bottom (`Kernel → Restart & Run All`).

## 📈 Results Summary

The notebook reports and compares, for both the Decision Tree and Random Forest:
- Accuracy, Precision, Recall, F1-score
- Confusion matrices
- ROC curves and AUC scores
- A Random Forest feature-importance ranking

In general, the Random Forest achieves more stable, higher performance than the single
Decision Tree by averaging many de-correlated trees, while the single tree remains useful for
its interpretability.

## 🔮 Possible Extensions

- Hyperparameter tuning with Grid Search / Random Search
- k-fold cross-validation for more robust performance estimates
- Gradient boosting models (XGBoost, LightGBM)
- Deploying the trained model as a simple API or Streamlit app

## 🛠️ Tech Stack

- Python 3.10+
- pandas, numpy — data handling
- scikit-learn — modeling & evaluation
- matplotlib, seaborn — visualization
- Jupyter Notebook

## 📄 License

This project is licensed under the [MIT License](LICENSE).

## 🙏 Acknowledgments

- Dataset: [UCI Machine Learning Repository — Heart Disease Data Set](https://archive.ics.uci.edu/dataset/45/heart+disease)
- Original data collection: Cleveland Clinic Foundation
