# Used Car Price Prediction 🚗

## Overview
This project aims to predict the price of used cars based on their features like make, model, age, and condition. The final model uses an XGBoost Regressor, which was selected after a comparative analysis with an Artificial Neural Network.

---

## Methodology
1.  **Data Cleaning**: Handled missing values and corrected data types.
2.  **Feature Engineering**: 
    * Scaled numerical features (`condition`,`age`, `odometer`) using `StandardScaler`.
    * Encoded categorical features using `OneHotEncoder`.
    * Created custom categories for rare features (e.g., `interior` color).
3.  **Model Selection**:
    * Trained and evaluated both an ANN (using TensorFlow/Keras) and an XGBoost model.
    * Used **Optuna** for comprehensive hyperparameter tuning of both architectures.
4.  **Final Model**: XGBoost was chosen as the final model due to its superior performance.

---

## Results
The final XGBoost model achieved the following performance on the unseen test set:
* **R² Score**: 0.7714
* **Adjusted R² Score**: 0.7708

### Feature Importance
The most influential features in the model's predictions were:

| Feature      | Importance |
|--------------|------------|
| body_sedan   | 0.103      |
| model_F-150  | 0.077      |
| trim_LX      | 0.077      |
| ...          | ...        |


---

## How to Run
1.  Clone this repository.
2.  Set up a virtual environment and install the required packages:
    ```bash
    pip install -r requirements.txt
    ```
3.  Run the main pipeline:
    ```bash
    python main.py
    ```