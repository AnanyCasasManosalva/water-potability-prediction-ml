# 💧 Water Potability Prediction Using Machine Learning

## 📌 Project Overview
Access to safe drinking water is essential for human health. Water quality is usually assessed through laboratory analysis of parameters such as pH, Hardness and Turbidity. This study explores whether machine learning can support this assessment.

## 🎯 Objective
To evaluate and compare several machine learning models for predicting water potability from nine physicochemical parameters and to interpret the results from an environmental point of view.

## 📊 Dataset
The [Water Quality](https://www.kaggle.com/datasets/adityakadiwal/water-potability) dataset by Aditya Kadiwal (Kaggle) contains 3,276 water samples:
- **Features:** ph, Hardness, Solids, Chloramines, Sulfate, Conductivity, Organic_carbon, Trihalomethanes and Turbidity
- **Target variable (Potability):** 1 = Potable, 0 = Non-Potable

## ⚙️ Methodology
1. Exploratory Data Analysis (EDA)
2. Data Quality Assessment
3. Data Preprocessing (median imputation, outlier handling and feature engineering)
4. Dataset Preparation for Modelling (stratified 80/20 split and standardisation)
5. Model Selection and Training
6. Model Evaluation
7. Model Optimisation (Grid Search)
8. Model Interpretation (feature importance and comparison with the EU and WHO drinking water guidelines)

## 🤖 Machine Learning Models
- Logistic Regression (LR)
- K-Nearest Neighbors (KNN)
- Support Vector Machine (SVM)
- Gradient Boosting (GB)
- Random Forest (RF)

## 📏 Evaluation Metrics
Accuracy, Precision, Recall, F1-score (main metric), ROC-AUC, Generalisation Gap and Cross-Validation Accuracy.

## 🔍 Key Insights
- All parameters overlap strongly between Potable and Non-Potable samples, so no single parameter can classify water on its own.
- Correlations between parameters are very weak and there is no multicollinearity, so all nine parameters are retained.
- The models tend to favour the Non-Potable class, which is the safer error for drinking water.

## 🚀 Results
**Random Forest (RF)** was selected as the final Optimised Model:

| Metric | Value |
|---|---|
| Accuracy | 0.666 |
| F1-score (Potable) | 0.428 |
| ROC-AUC | 0.650 |
| CV Accuracy | 0.673 |

Its performance is moderate and its overfitting risk is high. In addition, the Potable and Non-Potable classes of the dataset do not follow the drinking water guidelines, so the model should not replace laboratory analysis.

## ⚠️ Limitations
- The source of the dataset is not documented, and the relationship between Solids and Conductivity suggests that the data may be synthetic.
- No sample complies with all the guidelines, and no microbiological parameters are included.

## 📁 Repository Structure
- `water_potability_prediction.ipynb`: main notebook
- `water_potability.csv`: dataset
- `.png` files: illustrative figures displayed in the notebook, generated with Claude using Python
- `README.md`: project overview
- `LICENSE`: usage terms

## ▶️ How to Run
Python 3.11 with pandas, numpy, matplotlib, seaborn, statsmodels and scikit-learn. Place the CSV and PNG files in the same folder as the notebook and run all cells. Hyperparameter Tuning may take about 10 minutes.

## 👩‍🔬 Author
**Anany Casas Manosalva**, Environmental Engineer, MSc in Data Analytics
