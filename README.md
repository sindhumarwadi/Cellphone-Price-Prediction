# 📱 Cellphone Price Range Prediction

## 📌 Project Overview

This project focuses on predicting the price range of mobile phones based on their technical specifications using Machine Learning classification algorithms.

The objective is to help a new mobile company understand how different mobile features influence price categories and make better pricing decisions.

## 🎯 Business Problem

A new mobile company wants to compete with established smartphone brands in the market.

The company needs to understand the relationship between mobile specifications and their price ranges.

This project uses Machine Learning to classify mobile phones into four price categories based on their specifications.

## 🎯 Project Objectives

- Perform Exploratory Data Analysis (EDA).
- Understand the relationship between mobile features and price ranges.
- Clean and preprocess the dataset.
- Build and compare multiple Machine Learning models.
- Perform hyperparameter tuning.
- Select the best-performing classification model.
- Provide business recommendations based on model analysis.

## 📂 Dataset Description

- Total Records: 2,000
- Total Columns: 21
- Input Features: 20
- Target Variable: `price_range`
- Missing Values: 0
- Duplicate Records: 0

### Target Variable

The target variable `price_range` contains four categories:

| Value | Price Category |
|---|---|
| 0 | Low Cost |
| 1 | Medium Cost |
| 2 | High Cost |
| 3 | Very High Cost |

### Important Features

- RAM
- Battery Power
- Pixel Height
- Pixel Width
- Internal Memory
- Mobile Weight
- Camera Specifications
- Screen Dimensions
- Connectivity Features

## 🛠️ Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Git & GitHub

## 🔍 Exploratory Data Analysis

Key findings from the analysis:

- The dataset contains 2,000 records with balanced target classes.
- No missing values or duplicate records were found after data validation.
- RAM has the strongest correlation with price range (0.917).
- Battery power, pixel width, and pixel height also show relationships with price range.
- RAM is the most influential feature in the final model analysis.

## ⚙️ Machine Learning Models

The following classification algorithms were implemented and evaluated:

| Model | Accuracy |
|---|---:|
| Logistic Regression | 96.5% |
| Decision Tree | 83.0% |
| Random Forest | 88.0% |
| K-Nearest Neighbors | 50.0% |
| Support Vector Machine | 89.5% |
| Tuned Logistic Regression | **97.5%** |

## 🏆 Final Model

**Tuned Logistic Regression** was selected as the final model.

### Hyperparameter Tuning

- C: 10
- Solver: lbfgs
- Class Weight: None

### Final Model Performance

| Evaluation Metric | Score |
|---|---:|
| Accuracy | 97.5% |
| Precision | 97.5% |
| Recall | 97.5% |
| F1 Score | 97.5% |

The model correctly classified 390 out of 400 test records.

## 📊 Business Recommendations

- RAM should be considered a major factor when deciding mobile price categories.
- Higher RAM configurations can be positioned in higher price segments.
- Battery capacity and display specifications should also be considered while designing mobile products.
- Machine Learning predictions can help the company make data-driven pricing decisions.
- The company can use these insights to develop mobile phones for different customer segments.

## 📝 Conclusion

The project successfully developed a Machine Learning classification model to predict mobile phone price ranges based on technical specifications.

Among the evaluated models, Tuned Logistic Regression achieved the best test accuracy of **97.5%**.

The analysis highlights RAM as the most influential feature for predicting mobile price categories.

This project demonstrates how Machine Learning can support product planning and pricing decisions in the smartphone industry.

## 👩‍💻 Author

**Sindhutai Marwadi**

GitHub: [sindhumarwadi](https://github.com/sindhumarwadi)

## 📁 Project Repository

[Cellphone Price Prediction](https://github.com/sindhumarwadi/Cellphone-Price-Prediction)