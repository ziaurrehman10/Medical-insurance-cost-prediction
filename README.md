# Insurance Regression using Artificial Neural Network (ANN)

## Overview

This project implements an **Artificial Neural Network (ANN)** to predict insurance costs using a regression dataset from Kaggle. The objective is to build, train, and evaluate a deep learning model capable of predicting insurance-related values based on customer features.

## Dataset

* **Source:** Kaggle Insurance Regression Dataset
* **Task:** Regression
* **Training Samples:** 80,000
* **Features:** 52
* **Target Variable:** Insurance Charges / Target Value

## Technologies Used

* Python
* NumPy
* Pandas
* Matplotlib
* Scikit-learn
* TensorFlow / Keras

## Project Workflow

1. Import required libraries.
2. Load the dataset.
3. Perform data preprocessing.
4. Handle categorical variables using encoding.
5. Split the dataset into training and testing sets.
6. Scale the feature values using `StandardScaler`.
7. Build an Artificial Neural Network (ANN).
8. Compile the model using the Adam optimizer and Mean Squared Error (MSE) loss.
9. Train the model with Early Stopping to reduce overfitting.
10. Evaluate the model on the test dataset.
11. Generate predictions.
12. Calculate evaluation metrics.
13. Visualize training and validation loss.

## Model Architecture

* Input Layer
* Hidden Dense Layers with ReLU activation
* Output Layer with one neuron for regression

## Loss Function

* Mean Squared Error (MSE)

## Optimizer

* Adam

## Evaluation Metrics

The following metrics are used to evaluate model performance:

* Mean Absolute Error (MAE)
* Mean Squared Error (MSE)
* Root Mean Squared Error (RMSE)
* R² Score

## Results

The model successfully learns the relationship between the input features and the target variable. During training, both the training and validation loss decrease significantly, indicating effective learning. Early Stopping is used to prevent overfitting by restoring the best-performing model weights.

## Project Structure

```
Insurance_ANN/
│
├── insurance_ann.ipynb
├── README.md

```

## Installation

Install the required Python libraries:

```bash
pip install numpy pandas matplotlib scikit-learn tensorflow
```

## How to Run

1. Open the Jupyter Notebook.
2. Install the required libraries.
3. Load the dataset.
4. Run each notebook cell from top to bottom.
5. Train the ANN model.
6. Evaluate the model and view the prediction results.

## Future Improvements

* Hyperparameter tuning
* Dropout regularization
* Learning rate optimization
* Cross-validation
* Feature engineering
* Compare ANN with other regression models such as Random Forest, XGBoost, and Gradient Boosting.

## Author

**Zia Urrehman**

## License

This project is developed for educational purposes as part of a Machine Learning and Deep Learning assignment.
