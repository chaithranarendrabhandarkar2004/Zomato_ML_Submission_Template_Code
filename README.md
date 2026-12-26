# Zomato Restaurant Rating Prediction 🍽️

## 📌 Project Overview
This project uses Machine Learning and Natural Language Processing (NLP) to predict restaurant ratings based on customer reviews and restaurant-related features.

The goal is to analyse customer feedback, process review text, and compare different machine learning models to identify the best-performing rating prediction model.

## 🎯 Objectives
- Clean and preprocess restaurant review data.
- Combine restaurant metadata with customer reviews.
- Convert review text into numerical features using TF-IDF.
- Extract useful numerical features from restaurant and reviewer information.
- Train and evaluate multiple Machine Learning models.
- Predict ratings using the trained model.

## 🛠️ Technologies Used
- Python
- Pandas and NumPy
- Scikit-learn
- Natural Language Processing (NLP)
- TF-IDF Vectorization
- SciPy
- Joblib
- Google Colab

## 📂 Project Files
- `Zomato_Rating_Prediction_Improved.ipynb` – Main notebook containing data preprocessing, feature engineering, model training, evaluation, and prediction.
- `Zomato Restaurant names and Metadata.csv` – Restaurant metadata dataset.
- `Zomato Restaurant reviews.csv` – Customer reviews dataset.

## ⚙️ Machine Learning Workflow
1. Data loading and exploration
2. Data cleaning and preprocessing
3. Merging restaurant metadata and review datasets
4. Text preprocessing and TF-IDF feature extraction
5. Numerical feature engineering
6. Training and testing data preparation
7. Model training and comparison
8. Model evaluation and sample predictions

## 🤖 Models Implemented
- Linear Regression
- Random Forest Regressor
- Gradient Boosting Regressor

## 📊 Model Performance

| Model | RMSE | MAE | R² Score |
|---|---:|---:|---:|
| Linear Regression | 0.8858 | 0.6945 | 0.6490 |
| Random Forest | **0.8460** | **0.6129** | **0.6798** |
| Gradient Boosting | 0.9298 | 0.7239 | 0.6132 |

**Best-performing model:** Random Forest Regressor, based on the current test-set results.

## 🚀 How to Run the Project
1. Clone or download this repository.
2. Open `Zomato_Rating_Prediction_Improved.ipynb` in Google Colab.
3. Upload both CSV datasets to the Colab runtime.
4. Run all notebook cells.
5. Review the model evaluation results and sample predictions.

## 🔍 Key Highlights
- Combined text-based and numerical features.
- Used TF-IDF with unigrams and bigrams.
- Compared three regression algorithms.
- Evaluated models using RMSE, MAE, and R².
- Saved the Random Forest model and TF-IDF vectorizer using Joblib.

## ⚠️ Limitations
The reported performance is based on the current train-test split and may vary with different data. Sample prediction inputs use illustrative numerical feature values. Further validation is required before real-world deployment.

## 👨‍💻 Project Purpose
This project demonstrates practical applications of Python, Machine Learning, NLP, feature engineering, and model evaluation in restaurant rating prediction.
