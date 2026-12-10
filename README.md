# 💧 Water Potability Prediction Using Machine Learning

## 📌 Project Overview
Access to safe drinking water is essential for human health. This study applies machine learning techniques to physicochemical water quality parameters in order to classify water samples as **Potable** or **Non-Potable**.

## 🎯 Objective
To evaluate and compare several machine learning models for predicting water potability from nine physicochemical parameters, to select the model with the best overall performance and to interpret the results from an environmental point of view.

## 📊 Dataset
The [Water Quality](https://www.kaggle.com/datasets/adityakadiwal/water-potability) dataset by Aditya Kadiwal (Kaggle) contains 3,276 water samples:

- **Features:** ph, Hardness, Solids, Chloramines, Sulfate, Conductivity, Organic_carbon, Trihalomethanes and Turbidity
- **Target variable (Potability):** 1 = Potable, 0 = Non-Potable

## ⚙️ Methodology
The study follows these chapters of the notebook:

5. Exploratory Data Analysis (EDA)
6. Data Quality Assessment
7. Data Preprocessing
8. Dataset Preparation for Modelling
9. Model Selection and Training
10. Model Evaluation
11. Model Optimisation
12. Model Interpretation

## 🤖 Machine Learning Models
The following machine learning models were trained and compared:

- Logistic Regression (LR)
- K-Nearest Neighbors (KNN)
- Support Vector Machine (SVM)
- Gradient Boosting (GB)
- Random Forest (RF)

## 📏 Evaluation Metrics
The performance of the models was evaluated using the following metrics:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Generalisation Gap
- Cross-Validation Accuracy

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

Its performance is moderate and its overfitting risk is high. In addition, the Potable and Non-Potable classes of the dataset do not follow the drinking water guidelines, so the model should not replace the assessment of water quality against these guidelines.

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
Python 3.11 with pandas, numpy, matplotlib, seaborn, statsmodels and scikit-learn. Place the CSV and PNG files in the same folder as the notebook and run all cells. 

## 👩‍🔬 Author
**Anany Casas Manosalva**, Environmental Engineer, MSc in Data Analytics
