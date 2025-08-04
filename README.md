# Car Price Prediction in the US Market

## Problem Statement

A Chinese automobile company aims to enter the US market and wants to understand the key factors that influence car pricing in this region. This project uses machine learning to model and predict car prices using a dataset of vehicles sold in the American market. The goal is to help the company adjust its design and business strategy to compete effectively with existing US and European car brands.

---

## Business Objectives

- Identify the **significant variables** that affect car prices in the US.
- Build a robust model to **predict car prices** using machine learning.
- Help the company align its car design and features with the **expected market value**.
- Use feature insights to inform **strategic business decisions** and **product planning**.

---

## Methodology

###  Steps Performed:

1. **Data Loading & Cleaning**
   - Loaded and preprocessed dataset.
   - Extracted relevant features and corrected anomalies (e.g., typos in car brands).
   
2. **Exploratory Data Analysis (EDA)**
   - Visualized data distributions and feature relationships.
   - Analyzed feature correlations with the price.

3. **Model Implementation**
   - Trained and evaluated 5 regression algorithms:
     - Linear Regression
     - Decision Tree Regressor
     - Random Forest Regressor
     - Gradient Boosting Regressor
     - Support Vector Regressor

4. **Model Evaluation**
   - Compared models using:
     - R² Score
     - Mean Squared Error (MSE)
     - Mean Absolute Error (MAE)
   - Selected the best-performing model based on metrics.

5. **Feature Importance Analysis**
   - Identified top factors influencing car prices using Random Forest.

6. **Hyperparameter Tuning**
   - Used GridSearchCV to optimize the best model’s parameters.

7. **Feature Selection**
   - Applied SelectFromModel to reduce noise and improve interpretability.

---


-  **Best Model**: Random Forest Regressor (with tuning)
- **Top Features**:
  - `enginesize`, `horsepower`, `curbweight`, `CarBrand`, `highwaympg`, `citympg`

---

## 🧾 Dataset

- 📄 File: `CarPrice_Assignment.csv`
- Source: Provided via project specifications
- Size: 205 rows × 26 columns

---

## 🛠️ Technologies Used

- Python
- Jupyter Notebook
- Scikit-learn
- Pandas, NumPy
- Matplotlib, Seaborn

---

##  How to Run

1. Clone the repo:
   ```bash
   git clone https://github.com/yourusername/car-price-prediction.git
   cd car-price-prediction

