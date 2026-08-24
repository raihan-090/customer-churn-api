# Customer Churn Prediction API

A machine learning project that predicts whether a telecom customer is likely to churn based on their customer and service information.

The trained machine learning model is exposed as a REST API using FastAPI.

## Project Overview

Customer churn prediction helps businesses identify customers who are likely to leave their service.

This project uses the Telco Customer Churn dataset to:

- Perform Exploratory Data Analysis (EDA)
- Clean and preprocess customer data
- Train machine learning models
- Compare model performance
- Perform hyperparameter tuning
- Save the best-performing model
- Deploy the model through a FastAPI REST API

## Machine Learning

### Models Used

- Logistic Regression
- Random Forest Classifier

The final model was selected after comparing performance and tuning hyperparameters using GridSearchCV.

### Evaluation Metrics

The model was evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

Since identifying customers who are likely to churn is important, recall for the churn class was given particular attention.

## Data Preprocessing

The preprocessing pipeline includes:

- Handling missing values
- Standardizing numerical features
- One-hot encoding categorical features
- Combining preprocessing and model training using a Scikit-learn Pipeline

## API

The trained model is served using FastAPI.

### Endpoint

POST /predict

The API accepts customer information and returns:

- Churn prediction
- Churn probability
- Risk level

### Example Response

{
  "prediction": "Yes",
  "churn_probability": 0.813,
  "risk_level": "High"
}

## Project Structure

customer-churn-api/
│
├── data/
│   └── raw/
│       └── Telco-Customer-Churn.csv
│
├── models/
│   └── churn_model.pkl
│
├── notebooks/
│   └── 01_eda.ipynb
│
├── src/
│   └── main.py
│
├── tests/
│
├── .gitignore
├── requirements.txt
└── README.md

## Running the Project

### 1. Clone the repository

git clone <your-github-repository-url>
cd customer-churn-api

### 2. Create and activate the virtual environment

python -m venv venv

Windows:

venv\Scripts\activate

### 3. Install dependencies

pip install -r requirements.txt

### 4. Start the API

uvicorn src.main:app --reload

### 5. Open Swagger UI

http://127.0.0.1:8000/docs

Use the /predict endpoint to test the model.

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- FastAPI
- Uvicorn
- Joblib

## Future Improvements

- Add a frontend interface
- Deploy the API to the cloud
- Add automated tests
- Add model monitoring
- Experiment with additional machine learning models