# 🩺 Disease Prediction System

## Project Overview

Disease Prediction System is an AI-powered machine learning application that predicts the likelihood of diseases based on user-provided symptoms. The system analyzes symptom data using a trained machine learning model and provides quick and accurate predictions to assist users in understanding potential health conditions.

Built using Python, Flask, Scikit-learn, Pandas, and NumPy, this project demonstrates the practical implementation of machine learning, data preprocessing, and web development to create an intelligent healthcare prediction system.

---

## Features

* Disease Prediction Using Symptoms
* Machine Learning-Based Classification
* User-Friendly Web Interface
* Fast and Accurate Predictions
* Symptom-Based Input System
* Real-Time Prediction Results
* Data Preprocessing
* Responsive Design
* Easy-to-Use Interface
* Lightweight Application

---

## Technologies Used

* Python
* Flask
* Scikit-learn
* Pandas
* NumPy
* HTML5
* CSS3
* Bootstrap
* Machine Learning

---

## Project Structure

```
Disease-Prediction-System/

├── app.py

├── model.py

├── predict.py

├── train_model.py

├── dataset/

├── static/

├── templates/

├── models/

├── requirements.txt

├── .gitignore

└── README.md
```

---

## Installation Steps

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/Disease-Prediction-System.git

cd Disease-Prediction-System
```

### 2. Create Virtual Environment

```bash
python -m venv venv
```

### 3. Activate Virtual Environment

Windows:

```bash
venv\Scripts\activate
```

Linux/Mac:

```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Run the Application

```bash
python app.py
```

### 6. Open the Application

Visit:

```
http://127.0.0.1:5000
```

---

## System Workflow

### User Input

* Enter symptoms through the web interface.
* Validate user input.
* Process symptom data.
* Prepare input for prediction.

### Disease Prediction

* Load the trained machine learning model.
* Analyze symptom patterns.
* Predict the most likely disease.
* Generate prediction results.

### Result Display

* Display predicted disease.
* Show prediction confidence (if available).
* Present results in an easy-to-understand format.
* Allow users to make multiple predictions.

---

## Core Modules

### Data Processing Module

* Dataset Loading
* Data Cleaning
* Feature Encoding
* Data Preparation

### Machine Learning Module

* Model Training
* Disease Classification
* Prediction Engine
* Model Evaluation

### Prediction Module

* Symptom Analysis
* Disease Prediction
* Result Generation
* Confidence Calculation

### User Interface Module

* Symptom Input Form
* Prediction Results
* Responsive Web Pages
* User Interaction

---

## Requirements

```text
Flask
Scikit-learn
Pandas
NumPy
Joblib
```

Install all requirements using:

```bash
pip install -r requirements.txt
```

---

## Future Enhancements

* Multiple Disease Prediction Models
* Doctor Recommendation System
* Medicine Suggestions
* Health Report Generation
* Medical History Tracking
* AI Chatbot Integration
* Cloud Deployment
* Mobile Application Support

---

## Author

Developed by: **Barnali Bhowmik**

---

## License

This project is created for educational and learning purposes. Feel free to modify and improve it as needed.

⭐ If you find this project useful, please give it a star.
