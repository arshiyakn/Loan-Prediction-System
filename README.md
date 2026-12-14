# Loan Prediction System

## Project Overview

The **Loan Prediction System** is a Machine Learning-based application designed to predict whether a loan application will be approved or rejected based on an applicant's personal, financial, and credit-related information.

The project involves data preprocessing, model training, and performance evaluation using multiple classification algorithms, including Logistic Regression, Gaussian Naive Bayes, Support Vector Machine, Decision Tree, and Random Forest.

To prepare the data for model training, numerical and categorical features are processed using StandardScaler and OneHotEncoder, respectively. ColumnTransformer and Scikit-learn Pipelines are used to combine preprocessing and model training into a structured workflow.

All five models are trained and evaluated using training and testing datasets. Their performance is compared using accuracy scores to identify the best-performing model.

The selected model is then integrated into an interactive **Streamlit web application**, where users can enter applicant details and receive an instant prediction indicating whether the loan is likely to be approved or rejected.

This project demonstrates the practical application of Machine Learning in financial decision-making, covering the complete workflow from data preprocessing and model evaluation to building a user-friendly prediction interface.

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Streamlit
- Pickle

## Machine Learning Algorithms

The following classification algorithms are implemented:

1. Logistic Regression
2. Gaussian Naive Bayes
3. Support Vector Machine (SVM)
4. Decision Tree Classifier
5. Random Forest Classifier

## Data Preprocessing

- StandardScaler for numerical features.
- OneHotEncoder for categorical features.
- ColumnTransformer to apply preprocessing to selected columns.
- Pipeline to combine preprocessing and model training.

## Model Training and Evaluation

- Split the dataset into training and testing sets.
- Train five classification algorithms.
- Evaluate each model using accuracy scores.
- Compare model performance.
- Select the best-performing model for predictions.

## Application Features

- Interactive Streamlit web interface.
- User input for personal and financial details.
- Loan approval or rejection prediction.
- Instant prediction results.
- Integration of the trained machine learning pipeline.

## Project Structure

```text
NEW_ML_PROJECT/
│
├── app.py
├── experiment.ipynb
├── best model.pkl
├── cleaned_data.csv
├── loan_data.csv
├── logo.png
├── requirement.txt
├── README.md
└── .gitignore
```

## Installation and Setup

**1. Clone the repository**

```bash
git clone <your-github-repository-url>
```

**2. Navigate to the project directory**

```bash
cd NEW_ML_PROJECT
```

**3. Create a virtual environment**

```bash
python -m venv myenv
```

**4. Activate the virtual environment**

```bash
myenv\Scripts\activate
```

**5. Install the required libraries**

```bash
pip install -r requirement.txt
```

**6. Run the Streamlit application**

```bash
streamlit run app.py
```

## Prediction Output

The application displays one of the following results:

- **Loan Approved:** The model predicts loan approval.
- **Loan Rejected:** The model predicts loan rejection.

## Disclaimer

This project is developed for educational and demonstration purposes only. Predictions are based on the trained machine learning model and should not be considered actual financial or lending decisions.

## Author

Arshiya K N