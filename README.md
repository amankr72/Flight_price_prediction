# Flight Price Prediction with Random Forest Regressor

This project demonstrates how to build a predictive model for flight prices using scikit-learn's Random Forest Regressor. The workflow guides you from preprocessing the data, training and evaluating the model, interpreting feature importance, and tuning hyperparameters for optimal performance.

## Project Steps

### 1. Data Preprocessing

- Data is cleaned and prepared for modeling.
- Relevant features (e.g., flight class, duration, airline) are encoded and scaled as needed.

### 2. Model Training

- A Random Forest Regressor is trained using a standard train-test split.
- The model achieves a strong R² score of approximately **98.5%**, indicating a good fit to the data.

### 3. Model Evaluation

Evaluation metrics are calculated to quantify prediction errors in practical terms:
- **Mean Absolute Error (MAE):** Measures average absolute difference between predicted and actual prices.
- **Mean Squared Error (MSE):** Measures average squared difference, penalizing larger errors.
- **Root Mean Squared Error (RMSE):** Square root of MSE, representing error in original units.

### 4. Feature Importance Analysis

- Feature importance from the random forest reveals that **flight class** and **duration** are the most influential predictors of price.
- **Airline** is shown to have comparatively less impact.
- This insight helps stakeholders understand which factors most affect flight pricing.

### 5. Hyperparameter Tuning

To boost model performance, two tuning methods are explored:
- **Grid Search:** Exhaustive testing of all hyperparameter combinations (computationally expensive).
- **Randomized Search:** Efficiently samples combinations, finding good configurations with less computation.

After tuning, the model shows modest improvement in predictive accuracy.

## Key Insights

- **Flight class and duration** are primary drivers of flight prices.
- **Airline** feature is less impactful compared to other variables.
- Proper hyperparameter tuning can yield incremental performance gains.

## Usage

1. Clone the repository and install dependencies:
    ```bash
    git clone <repo-url>
    cd flight-price-prediction
    pip install -r requirements.txt
    ```

2. Prepare your dataset according to the instructions in `data_preprocessing.py`.

3. Train and evaluate the model:
    ```bash
    python train_model.py
    ```

4. Run hyperparameter tuning:
    ```bash
    python tune_hyperparameters.py
    ```

5. Review feature importance to interpret results.

## Dependencies

- Python 3.x
- scikit-learn
- pandas
- numpy

