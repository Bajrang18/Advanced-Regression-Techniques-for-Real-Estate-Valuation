# 🏡 Advanced Regression Techniques for Real Estate Valuation

## 📌 Project Overview
This project focuses on predicting residential property prices in Ames, Iowa using advanced machine learning regression techniques. The project is based on the famous Kaggle competition:

🔗 https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques

Unlike traditional price prediction systems that rely only on basic factors such as square footage or number of bedrooms, this project leverages **79 explanatory variables** to capture complex relationships affecting house prices.

The objective is to build a highly accurate regression model capable of estimating the final `SalePrice` of residential properties.

---

# 🎯 Problem Statement

The goal of this project is to develop a machine learning model that predicts the final selling price (`SalePrice`) of homes based on various numerical and categorical features.

The model considers advanced property characteristics such as:

- Basement quality
- Neighborhood impact
- Exterior quality
- Garage capacity
- Masonry veneer type
- Proximity to railroads
- Central air conditioning
- Foundation type
- House style
- And many more...

---

# 📂 Dataset Information

The dataset consists of:

| Dataset | Rows | Columns |
|---------|------|----------|
| Train Dataset | 1460 | 81 |
| Test Dataset | 1459 | 80 |

### 🎯 Target Variable
- `SalePrice` → Continuous numerical value in USD.

---

# 🧠 Features Used

## Numerical Features
Examples:
- `LotArea`
- `YearBuilt`
- `GrLivArea`
- `TotalBsmtSF`
- `GarageCars`

## Categorical Features
Examples:
- `Neighborhood`
- `HouseStyle`
- `Foundation`
- `ExterQual`
- `CentralAir`

---

# ⚙️ Technologies & Libraries Used

## Programming Language
- Python 3

## Libraries
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- LightGBM

---

# 🔍 Project Workflow

## 1️⃣ Data Collection
- Imported train and test datasets from Kaggle.

## 2️⃣ Data Preprocessing
- Handled missing values
- Removed unnecessary columns
- Treated categorical NA values as separate categories
- Detected skewed distributions

## 3️⃣ Exploratory Data Analysis (EDA)
Performed:
- Correlation analysis
- Heatmaps
- Distribution plots
- Outlier detection
- Feature importance visualization

## 4️⃣ Feature Engineering
Created meaningful features such as:
- `TotalSquareFootage`
- Age of house
- Total bathrooms
- Combined porch area

Applied:
- One-Hot Encoding
- Label Encoding
- Log transformation for skewed features

## 5️⃣ Model Building
Implemented and compared multiple regression algorithms:

### 🔹 Regularized Linear Models
- Ridge Regression
- Lasso Regression

### 🔹 Tree-Based Models
- Random Forest Regressor
- XGBoost Regressor
- LightGBM Regressor

### 🔹 Ensemble Techniques
- Stacking Regressor
- Blending Models

---

# 📊 Evaluation Metric

The project uses:

## Root Mean Squared Error (RMSE)

The competition evaluates models using the logarithm of predicted and actual sale prices.

### Formula:
RMSE(log(predicted_price), log(actual_price))

### Why Log Scale?
Using logarithmic transformation:
- Reduces impact of outliers
- Balances prediction errors across expensive and cheap houses
- Improves model stability

---

# 📈 Model Performance

| Model | RMSE Score |
|------|-------------|
| Ridge Regression | TBD |
| Lasso Regression | TBD |
| Random Forest | TBD |
| XGBoost | TBD |
| LightGBM | TBD |
| Stacking Model | TBD |

---

# 📁 Project Structure

```bash
├── data/
│   ├── train.csv
│   ├── test.csv
│
├── notebooks/
│   ├── EDA.ipynb
│   ├── Feature_Engineering.ipynb
│   ├── Model_Training.ipynb
│
├── outputs/
│   ├── submission.csv
│   ├── feature_importance.png
│
├── requirements.txt
├── README.md
```

---

# 🚀 How to Run the Project

## 1️⃣ Clone Repository

```bash
git clone https://github.com/your-username/house-price-prediction.git
```

## 2️⃣ Navigate to Project Directory

```bash
cd house-price-prediction
```

## 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

## 4️⃣ Run Jupyter Notebook

```bash
jupyter notebook
```

---

# 📌 Expected Deliverables

✅ Data cleaning and preprocessing notebook  
✅ Feature engineering pipeline  
✅ Visualizations and EDA reports  
✅ Trained machine learning models  
✅ Final prediction CSV file (`submission.csv`)  

---

# 📷 Sample Visualizations

- Correlation Heatmap
- Feature Importance Graph
- SalePrice Distribution
- Missing Value Analysis
- Regression Comparison Charts

---

# 🌟 Key Learning Outcomes

- Advanced Regression Techniques
- Feature Engineering
- Ensemble Learning
- Model Optimization
- Hyperparameter Tuning
- Data Preprocessing
- Real-world ML Workflow

---

# 🔥 Future Improvements

- Hyperparameter optimization using Optuna
- Deployment using Flask/Streamlit
- Automated feature selection
- Deep Learning approaches
- Real-time prediction web app

---

# 👨‍💻 Author

**Bajrang Kumar**

- M.Tech NIT Jalandhar in Mathematics and Computing 2025-27
- B.Tech CSE 2021-25
- GATE 2025 Qualified (DA)
- Machine Learning & Data Science Enthusiast

---

# 📜 License

This project is intended for educational and learning purposes.

---

# 🙌 Acknowledgements

- Kaggle
- Ames Housing Dataset
- Scikit-learn Documentation
- XGBoost & LightGBM Communities