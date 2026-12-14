# Heart Disease Classifier

A Machine Learning Project for Heart Disease Classification using Logistic Regression and Streamlit.

## Project Overview

Heart Disease Classifier is a machine learning application designed to demonstrate the use of predictive modeling in heart disease classification.

The project uses a trained Logistic Regression model and a Streamlit web application to provide an interactive interface for working with the classification model.

## Key Features

- Machine learning-based heart disease classification.
- Trained Logistic Regression model.
- Interactive Streamlit web application.
- Jupyter Notebook for project development and analysis.
- Reproducible environment setup using `requirements.txt`.

## Project Structure

```text
Heart-Disease-Classifier/
│
├── app.py
├── heart_disease_logistic_model.joblib
├── heart-disease-classification-phase-1.ipynb
├── __notebook_source__.ipynb
├── requirements.txt
├── README.md
└── .gitignore
```

## Technologies Used

- Python
- Scikit-learn
- Streamlit
- Joblib
- Jupyter Notebook

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/al-HarethSobehDev/Heart-Disease-Classifier.git
```

### 2. Navigate to the Project Directory

```bash
cd Heart-Disease-Classifier
```

### 3. Create a Virtual Environment

```bash
py -m venv venv
```

### 4. Activate the Virtual Environment

On Windows:

```bash
venv\Scripts\activate
```

### 5. Install Dependencies

```bash
py -m pip install -r requirements.txt
```

### 6. Run the Application

```bash
py -m streamlit run app.py
```

### 7. Open the Application

After running the command, Streamlit will display a local URL in the terminal. Open that URL in your web browser.

## Model Information

The project uses a trained Logistic Regression model stored in:

`heart_disease_logistic_model.joblib`

**Important:** Keep the model file in the same directory as `app.py` so the application can load it correctly.

## Notebook

The project includes Jupyter Notebook files containing the development and analysis work:

- `heart-disease-classification-phase-1.ipynb`
- `__notebook_source__.ipynb`

## Disclaimer

This project is intended for educational and research purposes only. It is not a substitute for professional medical advice, diagnosis, or treatment.

## Author

**Hareth Sobeh**

GitHub: [@al-HarethSobehDev](https://github.com/al-HarethSobehDev)

---

If you find this project useful, feel free to explore the repository and contribute.

