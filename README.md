# Medical Diagnosis Classification: Chronic Illness vs. Depression

## 📌 Project Overview
This project was developed as part of the **Applied AI (COMP534)** course at the **University of Liverpool**. The goal is to assist a medical clinic in diagnosing patients into three categories: **Chronic Illness (CI)**, **Depression**, or **Both**, based on a variety of clinical and lifestyle features.

The project follows a complete machine learning pipeline, including exploratory data analysis (EDA), data preprocessing, feature engineering, model training, and hyperparameter tuning.

## 📊 Dataset Description
The dataset contains clinical records of patients with features such as:
- **Primary Indicators:** Sleep quality index, physical pain score, stress level, and depression PHQ-9 score.
- **Symptom Metrics:** Fatigue severity scale, Post-Exertional Malaise (PEM) duration, and presence.
- **Lifestyle Factors:** Work status, social activity level, and exercise frequency.
- **Target Variable:** `diagnosis` (CI, Depression, or Both).

## 🛠️ Technologies Used
- **Language:** Python 3.x
- **Libraries:** - `Pandas` & `NumPy` (Data Manipulation)
  - `Matplotlib` & `Seaborn` (Data Visualisation)
  - `Scikit-Learn` (Machine Learning & Preprocessing)

## 🚀 Key Workflow
1. **Data Management:** - Cleaned data by removing out-of-range outliers (e.g., PHQ-9 scores > 27).
   - Handled multi-collinearity by dropping redundant features (e.g., `deep_sleep_quality_index`).
   - Encoded categorical variables for model compatibility.
2. **Experimental Protocol:** - Implemented an 80/20 train-test split.
   - Used Stratified K-Fold cross-validation to ensure robust evaluation.
3. **Modeling & Tuning:** - Compared multiple models including **Logistic Regression** and **Decision Trees**.
   - Performed hyperparameter optimisation using **GridSearchCV**.

## 📈 Results
- **Best Model:** Logistic Regression / Decision Tree.
- **Performance:** Achieved near-perfect classification on the test set.
- **Key Insight:** Feature importance analysis revealed that `pem_present` and `depression_phq9_score` are the most critical predictors for distinguishing between these conditions.

## 📂 File Structure
- `Chronic_Illness_Depression_Classification.ipynb`: The main execution notebook.
- `dataset_prepared.csv`: Preprocessed dataset used for training.
- `Project_Report_Medical_Diagnosis_ML.pdf`: Detailed technical report and analysis.
