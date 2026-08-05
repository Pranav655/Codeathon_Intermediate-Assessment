# Codeathon_Intermediate-Assessment


# Car Price Prediction using Machine Learning

## Project Overview

This project aims to predict the prices of cars in the American market using various machine learning regression algorithms. The objective is to identify the factors that significantly influence car prices and build a predictive model that can help automobile manufacturers make informed business decisions regarding pricing, design, and market strategy.

## Business Problem

A Chinese automobile company plans to enter the US automobile market by manufacturing cars locally. To compete effectively with existing US and European manufacturers, the company needs to understand the factors affecting car prices in the American market.

The developed model helps answer the following questions:

* Which variables significantly affect car prices?
* How accurately can car prices be predicted using the available features?
* Which machine learning model performs best for this prediction task?

---

## Dataset

The dataset contains information about different car models and their specifications, including:

* Car Name
* Symboling
* Fuel Type
* Aspiration
* Number of Doors
* Car Body
* Drive Wheel
* Engine Location
* Wheel Base
* Car Length
* Car Width
* Car Height
* Curb Weight
* Engine Type
* Number of Cylinders
* Engine Size
* Fuel System
* Horsepower
* Peak RPM
* City MPG
* Highway MPG
* Price (Target Variable)

---

## Technologies Used

* Python
* Jupyter Notebook
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

---

## Machine Learning Models Implemented

The following regression algorithms were implemented and compared:

1. Linear Regression
2. Decision Tree Regressor
3. Random Forest Regressor
4. Gradient Boosting Regressor
5. Support Vector Regressor (SVR)

---

## Project Workflow

### 1. Data Loading

* Imported the dataset.
* Explored its structure and summary statistics.

### 2. Data Preprocessing

* Checked for missing values.
* Removed duplicate records.
* Dropped unnecessary columns.
* Extracted company names from the car name.
* Corrected spelling inconsistencies in company names.
* Performed one-hot encoding for categorical variables.
* Applied feature scaling where required.

### 3. Model Building

Built and trained five regression models using an 80:20 train-test split.

### 4. Model Evaluation

Models were evaluated using:

* R² Score
* Mean Squared Error (MSE)
* Mean Absolute Error (MAE)

### 5. Feature Importance

Feature importance analysis was performed using the Random Forest Regressor to identify the variables with the greatest impact on car prices.

### 6. Hyperparameter Tuning

GridSearchCV was used to optimize the best-performing model and improve prediction accuracy.

---

## Evaluation Metrics

The following metrics were used to compare model performance:

* **R² Score** – Measures how well the model explains the variance in car prices.
* **Mean Squared Error (MSE)** – Measures the average squared prediction error.
* **Mean Absolute Error (MAE)** – Measures the average absolute prediction error.

The model with the highest R² score and the lowest MSE and MAE was selected as the best-performing model.

---

## Project Structure

```text
Car-Price-Prediction/
│
├── CarPricePrediction.ipynb
├── CarPrice_Assignment.csv
├── README.md
└── requirements.txt
```

---

## Requirements

Install the required Python libraries using:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

---

## How to Run

1. Clone this repository.
2. Install the required libraries.
3. Place `CarPrice_Assignment.csv` in the project directory.
4. Open `CarPricePrediction.ipynb` in Jupyter Notebook.
5. Run all the cells sequentially.
6. Review the evaluation metrics, feature importance analysis, and model comparison.

---

## Results

The regression models were compared using R² Score, MSE, and MAE. After evaluation, the best-performing model was selected based on its predictive accuracy. Hyperparameter tuning further improved the performance of the selected model.

---

## Future Improvements

* Perform advanced feature engineering.
* Handle outliers using robust techniques.
* Explore XGBoost and LightGBM models.
* Deploy the trained model as a web application using Flask or Streamlit.

---

## Author

**Pranav NV**

QA Engineer | Machine Learning Enthusiast

---

## License

This project is developed for educational purposes.
