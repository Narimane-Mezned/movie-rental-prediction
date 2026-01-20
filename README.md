# Predicting Movie Rental Durations

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Library](https://img.shields.io/badge/Library-Scikit--Learn-orange)
![Library](https://img.shields.io/badge/Library-Pandas-yellow)
![Status](https://img.shields.io/badge/Status-Completed-green)

## Project Overview
This project builds a machine learning regression model to predict the number of days a customer will rent a DVD. The primary objective was to achieve a **Mean Squared Error (MSE)** of less than 3 on the test set.

The project demonstrates the end-to-end data science process, from data preprocessing and feature engineering to model selection and evaluation, with a specific focus on preventing **data leakage** and handling unstructured text features.

## Key Technologies and Skills
* **Python**: Pandas, NumPy, Scikit-Learn, Matplotlib
* **Machine Learning**: Regression (Random Forest), Model Evaluation
* **Data Preprocessing**: Temporal Data Handling, Dummy Variable Creation, Text Parsing
* **Feature Selection**: Leakage Detection (removing `return_date`)

## Dataset
The dataset `rental_info.csv` contains information about movie rentals, including:
* **Movie Details**: Genre, Rental Rate, Release Year, Movie Length.
* **Rental Details**: Rental Date, Return Date.
* **Special Features**: A text column containing metadata like "Deleted Scenes" or "Trailers."

## Methodology

### 1. Data Cleaning and Feature Engineering
* **Target Creation**: The target variable ($y$) was calculated as:
  $$y = \text{Return Date} - \text{Rental Date}$$
* **Handling Categorical Data**:
    * Converted the unstructured `special_features` text column into binary dummy variables:
        * `deleted_scenes` ($1$ if present, $0$ if not)
        * `behind_the_scenes` ($1$ if present, $0$ if not)

### 2. Preventing Data Leakage
To ensure the model performs realistically in a production environment, I removed features unavailable at the moment of prediction:
* **`return_date`**: Dropped because it reveals the target variable directly.
* **`rental_date`**: Dropped to reduce noise.

### 3. Model Training
* **Algorithm**: Random Forest Regressor.
* **Hyperparameters**: $n\_estimators=100$, $random\_state=9$.
* **Rationale**: Random Forest was chosen over Linear Regression because it captures non-linear relationships between movie features better than linear models.
* **Data Split**: $80\%$ Training, $20\%$ Testing.


## Results
The model was evaluated using **Mean Squared Error (MSE)**, defined as:

$$MSE = \frac{1}{n} \sum_{i=1}^{n} (y_i - \hat{y}_i)^2$$

* **Target Threshold**: $< 3.0$
* **Achieved MSE**: **2.2**

The Random Forest model successfully predicted rental duration with an average error margin significantly lower than the project threshold.



## Acknowledgments
This project was completed as part of the **DataCamp Data Scientist Certification** track.