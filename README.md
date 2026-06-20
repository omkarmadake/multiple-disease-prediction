# Multiple Disease Prediction System using Machine Learning

## Overview

The Multiple Disease Prediction System is a machine learning-based web application that predicts the likelihood of three diseases:

* Diabetes
* Heart Disease
* Parkinson’s Disease

The system uses trained machine learning models and provides a simple web interface built using Streamlit for user interaction.

---

## Features

* Predict Diabetes risk
* Predict Heart Disease risk
* Predict Parkinson’s disease risk
* User-friendly web interface
* Fast prediction results using trained ML models

---

## Technologies Used

### Frontend

* Streamlit

### Backend

* Python

### Machine Learning

* Scikit-learn
* NumPy
* Pickle

---

## Project Structure

multiple-disease-prediction/
│
├── app.py
├── requirements.txt
├── README.md
├── saved_models/
│   ├── diabetes_model.sav
│   ├── heart_disease_model.sav
│   └── parkinsons_model.sav
│
├── datasets/
│   ├── diabetes.csv
│   ├── heart.csv
│   └── parkinsons.csv
│
├── notebooks/
│   ├── diabetes.ipynb
│   ├── heart.ipynb
│   └── parkinsons.ipynb

---

## Disease Prediction Modules

### Diabetes Prediction

Predicts whether a person is diabetic based on:

* Pregnancies
* Glucose
* Blood Pressure
* Skin Thickness
* Insulin
* BMI
* Diabetes Pedigree Function
* Age

---

### Heart Disease Prediction

Predicts heart disease using parameters such as:

* Age
* Sex
* Chest Pain Type
* Blood Pressure
* Cholesterol
* Heart Rate
* Exercise Angina
* Thalassemia

---

### Parkinson’s Prediction

Predicts Parkinson’s disease using biomedical voice measurements.

---

## Installation

### Clone Repository

```bash
git clone https://github.com/yourusername/multiple-disease-prediction.git
cd multiple-disease-prediction
```

### Create Virtual Environment

```bash
uv venv
```

### Activate Virtual Environment

Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

Git Bash:

```bash
source .venv/Scripts/activate
```

---

### Install Dependencies

```bash
uv pip install -r requirements.txt
```

---

### Run Application

```bash
streamlit run app.py
```

Application will run on:
http://localhost:8501

---

## Libraries Used

* streamlit
* numpy
* scikit-learn
* streamlit-option-menu

---

## Future Enhancements

* Add more disease prediction models
* Improve model accuracy
* Deploy to cloud
* Add authentication system
* Store prediction history

---

## Author

Omkar Madake
B.Tech Student | Machine Learning Enthusiast
