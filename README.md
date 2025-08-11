# 🏠 House Rent Prediction

A Machine Learning project that predicts house rent prices in metro cities based on location, size, and other features.  
Built using **Python**, **Pandas**, **Scikit-Learn**, and **Jupyter/Google Colab**.

---

## 📌 Project Overview
This project leverages historical rental data to build a regression model capable of predicting monthly rent prices for properties in metro cities.  
It is adapted from the concepts of the *Codebasics Bengaluru Property Price Prediction* project, but utilizes a dedicated rent dataset sourced from Kaggle.

---

## 📂 Dataset
- **Source:** [Kaggle - House Rent Prediction](https://www.kaggle.com/datasets/souravbanerjee/house-rent-prediction-dataset)
- **Features:**
  - `BHK` – Number of Bedrooms
  - `Size` – Area in square feet
  - `Bathroom` – Number of bathrooms
  - `Location` – City/Locality
  - `Furnishing Status` – Furnished, Semi-Furnished, Unfurnished
  - `Tenant Preferred` – Family, Bachelor, Company
  - `Point of Contact` – Agent details (categorical)
  - `Rent` – Target variable (₹ per month)

---

## 🛠️ Technologies Used
- **Python 3**
- **Pandas**, **NumPy**
- **Matplotlib**, **Seaborn** (visualization)
- **Scikit-Learn** (model building)
- **Google Colab** (training environment)

---

## 📊 Approach
1. **Data Preprocessing**
   - Handling missing values
   - Converting categorical variables to numeric (One-Hot Encoding / Label Encoding)
   - Outlier removal
2. **Exploratory Data Analysis (EDA)**
   - Rent distribution
   - Feature correlations
3. **Model Building**
   - Linear Regression
   - Decision Tree Regressor
   - Random Forest Regressor
4. **Evaluation Metrics**
   - R² Score
   - Mean Absolute Error (MAE)
   - Mean Squared Error (MSE)


   git clone https://github.com/yourusername/house-rent-prediction.git
   cd house-rent-prediction
