# 🏡 California Housing Price Prediction (End-to-End ML)

> A complete Machine Learning pipeline to predict housing prices in California. This project demonstrates the transition from exploratory analysis (Jupyter Notebooks) to production-ready code (Python Script).

## 📌 Project Overview
The goal of this project is to predict median house values based on 1990 census data. It implements a robust pipeline that handles data cleaning, feature engineering, and model training automatically.

**Key Features:**
* **Stratified Sampling:** Ensures the test set represents all income categories fairly.
* **Automated Pipeline:** Uses Scikit-Learn's `ColumnTransformer` to handle numerical scaling and categorical encoding (One-Hot) in a single step.
* **Dual-Mode Script:** The main script (`src/main.py`) automatically switches between **Training Mode** (if no model exists) and **Inference Mode** (if a model is found).

## 📂 Repository Structure

* **`notebooks/`**: Step-by-step research and analysis.
    * `01_EDA.ipynb`: Visualizing geographical data and feature distributions.
    * `02_Stratified_Sampling.ipynb`: creating a representative test set.
    * `03_Feature_Engineering.ipynb`: Experiments with data transformations.
* **`src/main.py`**: The final, clean production script. It consolidates all the logic from the notebooks into a single executable file.
* **`data/`**: Folder for storing `housing.csv` (ignored by Git).

## 🛠️ Tech Stack
* **Language:** Python 3.10+
* **Libraries:** Scikit-Learn, Pandas, NumPy, Joblib, Matplotlib

## 🚀 How to Run

### 1. Setup
Clone the repository and install the dependencies:
```bash
git clone [https://github.com/Balparteek/California-Housing-ML.git](https://github.com/Balparteek/California-Housing-ML.git)
cd California-Housing-ML
pip install -r requirements.txt