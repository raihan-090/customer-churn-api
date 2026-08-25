# Customer Churn Prediction API

A machine learning web application that predicts whether a telecom customer is likely to churn based on their customer and service information.

The project combines a trained machine learning model, a FastAPI REST API, and a web-based frontend to provide real-time customer churn predictions.

## Live Demo

### Frontend

https://customer-churn-api-1-i6a5.onrender.com

### Backend API

https://customer-churn-api-2-pcyq.onrender.com

### API Documentation

https://customer-churn-api-2-pcyq.onrender.com/docs

The frontend communicates with the deployed FastAPI backend to obtain churn predictions.

---

## Project Overview

Customer churn prediction helps businesses identify customers who are likely to leave their service.

This project uses the Telco Customer Churn dataset to:

- Perform Exploratory Data Analysis (EDA)
- Clean and preprocess customer data
- Train machine learning models
- Compare model performance
- Perform hyperparameter tuning
- Save the trained model
- Expose the model through a FastAPI REST API
- Provide a web interface for making predictions
- Deploy the application to the cloud

---

## Application Workflow

The application follows this workflow:

```text
Customer Information
        │
        ▼
   Web Frontend
        │
        │ POST /predict
        ▼
   FastAPI Backend
        │
        ▼
Preprocessing Pipeline
        │
        ▼
Trained ML Model
        │
        ▼
Prediction + Probability + Risk Level
        │
        ▼
   Web Frontend
```

---

## Machine Learning

### Dataset

The project uses the Telco Customer Churn dataset containing customer demographic, account, and service-related information.

The model uses customer information such as:

- Tenure
- Internet service
- Online security
- Online backup
- Device protection
- Tech support
- Streaming services
- Contract type
- Paperless billing
- Payment method
- Monthly charges
- Total charges
- And other customer/service attributes

### Models Used

The project experiments with:

- Logistic Regression
- Random Forest Classifier

The final model was selected after comparing model performance and performing hyperparameter tuning using `GridSearchCV`.

### Evaluation Metrics

The model was evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

Since identifying customers who are likely to churn is important, particular attention was given to recall for the churn class.

---

## Data Preprocessing

The preprocessing pipeline includes:

- Handling missing values
- Standardizing numerical features
- One-hot encoding categorical features
- Combining preprocessing and model training using a Scikit-learn Pipeline

The complete trained pipeline is saved and loaded by the API for prediction.

---

## API

The trained machine learning pipeline is served using FastAPI.

### Endpoint

```text
POST /predict
```

The endpoint accepts customer information and returns:

- Churn prediction
- Churn probability
- Risk level

### Example Response

```json
{
  "prediction": "Yes",
  "churn_probability": 0.813,
  "risk_level": "High"
}
```

### API Documentation

Interactive Swagger API documentation is available at:

[https://customer-churn-api-2-pcyq.onrender.com/docs](https://customer-churn-api-2-pcyq.onrender.com/docs)

---

## Frontend

The project includes a web-based frontend that allows users to enter customer information and receive a churn prediction.

The frontend was built using:

- HTML
- CSS
- JavaScript

The frontend sends customer information to the deployed FastAPI backend and displays the prediction result and churn probability.

### Frontend Features

- Customer information input form
- Dropdown selections for categorical features
- Numerical input fields
- Churn prediction
- Churn probability
- Risk indication
- Responsive user interface

---

## Deployment

The application is deployed using Render.

### Backend Deployment

The FastAPI backend is deployed as a Render Web Service.

Backend:

[https://customer-churn-api-2-pcyq.onrender.com](https://customer-churn-api-2-pcyq.onrender.com)

### Frontend Deployment

The frontend is deployed as a Render Static Site.

Frontend:

[https://customer-churn-api-1-i6a5.onrender.com](https://customer-churn-api-1-i6a5.onrender.com)

### Deployment Architecture

```text
                   ┌─────────────────────────┐
                   │        User             │
                   └────────────┬────────────┘
                                │
                                ▼
                   ┌─────────────────────────┐
                   │   Render Static Site    │
                   │       Frontend          │
                   └────────────┬────────────┘
                                │
                         POST /predict
                                │
                                ▼
                   ┌─────────────────────────┐
                   │    Render Web Service   │
                   │      FastAPI API        │
                   └────────────┬────────────┘
                                │
                                ▼
                   ┌─────────────────────────┐
                   │   ML Preprocessing      │
                   │       Pipeline          │
                   └────────────┬────────────┘
                                │
                                ▼
                   ┌─────────────────────────┐
                   │    Trained ML Model     │
                   └────────────┬────────────┘
                                │
                                ▼
                   Prediction + Probability
```

---

## Project Structure

```text
customer-churn-api/
│
├── data/
│   └── raw/
│       └── Telco-Customer-Churn.csv
│
├── frontend/
│   ├── index.html
│   ├── script.js
│   └── style.css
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
```

---

## Running the Project Locally

### 1. Clone the Repository

```bash
git clone https://github.com/raihan-090/customer-churn-api.git

cd customer-churn-api
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

### 3. Activate the Virtual Environment

#### Windows

```bash
venv\Scripts\activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Start the FastAPI Backend

```bash
uvicorn src.main:app --reload
```

The API will be available at:

```text
http://127.0.0.1:8000
```

### 6. Open Swagger UI

```text
http://127.0.0.1:8000/docs
```

Use the `/predict` endpoint to test the model.

### 7. Run the Frontend

Open:

```text
frontend/index.html
```

in a browser.

Make sure the frontend's API URL points to the backend you want to use.

---

## Technologies Used

### Programming

- Python
- JavaScript
- HTML
- CSS

### Machine Learning

- Pandas
- NumPy
- Scikit-learn
- Joblib

### Backend

- FastAPI
- Uvicorn
- Pydantic

### Development & Deployment

- Git
- GitHub
- Render
- Jupyter Notebook

---

## Key Features

- Machine learning based churn prediction
- Data preprocessing pipeline
- Logistic Regression and Random Forest experimentation
- Hyperparameter tuning using GridSearchCV
- FastAPI REST API
- Interactive Swagger documentation
- Web-based prediction interface
- Churn probability estimation
- Risk-level classification
- Cloud deployment
- Frontend-backend integration

---

## Future Improvements

Possible future improvements include:

- Add automated unit and API tests
- Add model performance monitoring
- Add model explainability using SHAP
- Add visual analytics and customer risk dashboards
- Improve frontend user experience
- Experiment with additional machine learning algorithms
- Add CI/CD automation
- Add authentication and API security
- Monitor model drift after deployment

---

## Author

**Muhammed Raihan**

B.Tech Artificial Intelligence & Machine Learning

GitHub: [https://github.com/raihan-090](https://github.com/raihan-090)

---

## License

This project is intended for educational and portfolio purposes.
