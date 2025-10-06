# MakeMyTrip Price Prediction Model

## 📌 Project Overview
This project predicts the **price of travel packages** offered by MakeMyTrip using machine learning techniques. The model leverages both **text-based information** (like package details, itinerary, and hotel info) and **numerical features** (like hotel ratings, travel month, package type) to provide accurate price predictions.

**Goal:** Help MakeMyTrip optimize pricing strategies, plan marketing campaigns, and enhance customer satisfaction by understanding key factors influencing package pricing.

---

## 🗂 Dataset
The dataset includes information on various travel packages, including:

- **Package Name**
- **Destination**
- **Itinerary**
- **Places Covered**
- **Hotel Details**
- **Airline**
- **Sightseeing Places**
- **Cancellation Rules**
- **Numerical Features:** Package Type, Travel Month, Hotel Ratings, Start City, Travel Day, Travel Year
- **Target Variable:** `Per Person Price`

> ⚠️ Note: Ensure you have the dataset available or download it from the provided source before running the notebook.

---

## 🛠 Features
- **Text Embeddings:** Generated using `SentenceTransformer` to capture semantic meaning of text columns.
- **Dimensionality Reduction:** PCA applied to reduce embedding size while retaining important information.
- **Numerical Features:** One-hot encoded categorical variables and continuous numeric features.
- **Target:** Predict per person price for travel packages.

---

## 💻 Models Implemented
The following machine learning models were trained and evaluated:

| Model | Evaluation Metrics |
|-------|------------------|
| Linear Regression | RMSE, MAE, R², Adjusted R² |
| Decision Tree Regressor | RMSE, MAE, R², Adjusted R² |
| Random Forest Regressor | RMSE, MAE, R², Adjusted R² |

> Random Forest performed best overall, providing accurate predictions and capturing complex relationships between features.

---

## 📊 Key Insights
- **Top price drivers:** Hotel ratings, trip duration, destination, and package type.
- **Seasonality:** Prices tend to increase during peak months (e.g., December and summer vacations).
- **Package type:** Luxury and premium packages have higher price variance, indicating potential for targeted marketing.
- **Dynamic pricing opportunity:** Predicted prices can be used for adjusting packages dynamically to maximize revenue.

---

## ⚙️ How to Use
1. Clone the repository:
```bash
git clone https://github.com/Sharath432/MakeMyTrip-Price-prediction-Model.git
