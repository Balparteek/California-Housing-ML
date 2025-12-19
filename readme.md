# 🏡 California Housing Price Prediction (End-to-End ML)

> A complete Machine Learning pipeline to predict housing prices in California. This project demonstrates an end-to-end ML workflow, starting from data exploration in Jupyter Notebooks to a production-ready Python pipeline using Scikit-Learn.

## 📌 Project Overview
The goal of this project is to predict median house values using the California Housing dataset (1990 census data). It follows a structured and industry-style ML workflow, covering data analysis, preprocessing, feature engineering, model training, and evaluation.

**Key Highlights:**
* **Stratified Sampling:** Maintains representative income categories in train–test splits to avoid bias.
* **Modular Preprocessing:** Uses Scikit-Learn's `ColumnTransformer` and `Pipeline` for reproducible transformations.
* **Production Code:** Separates research (notebooks) from the final deployment script (`main.py`).

## 📂 Repository Structure

### 📁 `notebooks/` – Research & Experimentation
* **`Analyzing_data.ipynb`**: Initial data inspection and structure analysis.
* **`visualizing the data.ipynb`**: Exploratory Data Analysis (EDA) including geographical plotting and correlation matrices.
* **`Stratified_Shuffle.ipynb`**: Implementation of Stratified Shuffle Split to create representative train/test sets.
* **`Creating_a_test_set.ipynb`**: Validation of the test set distribution.
* **`handling categorical data.ipynb`**: Processing the 'Ocean Proximity' feature using One-Hot Encoding.
* **`featurescaling.ipynb`**: Applying Standardization/Normalization to numerical features.
* **`further preprocessing.ipynb`**: Cleaning missing values (Imputation) and refining features.
* **`scikit pipeline.ipynb`**: Consolidating all steps into a single Scikit-Learn `Pipeline`.

### Final Production Code
* **`main.py`**: The final production-ready script. It consolidates the logic from all notebooks into a robust pipeline that handles both Training and Inference automatically.

### 📁 `data/`
* **`housing.csv`**: The raw dataset (ignored by version control).

## 🛠️ Tech Stack
* **Python 3.10+**
* **Libraries:** Pandas, NumPy, Scikit-Learn, Matplotlib, Joblib

## 🚀 How to Run

### 1. Setup
Clone the repository and install dependencies:
```bash
git clone https://github.com/Balparteek/California-Housing-ML.git
cd California-Housing-ML
pip install -r requirements.txt