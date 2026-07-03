# 🚢 Titanic Survival Prediction

A Machine Learning project that predicts whether a passenger survived the Titanic disaster using passenger information such as age, gender, ticket class, fare, and family details. This project uses data preprocessing pipelines, exploratory data analysis (EDA), and multiple classification algorithms to build accurate prediction models.

## 📌 Project Overview

The Titanic dataset is one of the most popular beginner-friendly datasets in Machine Learning. The goal is to predict passenger survival based on various features provided in the dataset.

This project includes:

* Data collection from Kaggle
* Data cleaning and preprocessing
* Exploratory Data Analysis (EDA)
* Feature engineering
* Model training and evaluation
* Prediction generation for Kaggle submission

---

## 📂 Dataset

Dataset Source: Kaggle Titanic Competition

Files used:

* `train.csv` – Training dataset
* `test.csv` – Testing dataset
* `submission.csv` – Generated predictions

Target Variable:

* `Survived`

  * 0 = Did Not Survive
  * 1 = Survived

---

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Scikit-Learn
* Matplotlib
* Seaborn
* Google Colab
* Kaggle API

---

## 📊 Features Used

The following features were selected for model training:

* Pclass
* Sex
* Age
* SibSp
* Parch
* Fare
* Embarked

---

## 🔄 Data Preprocessing

### Numerical Features

* Missing value imputation using median values
* Standardization using StandardScaler

### Categorical Features

* Missing value imputation using most frequent values
* One-Hot Encoding for categorical variables

A `ColumnTransformer` pipeline was used to automate preprocessing.

---

## 🤖 Machine Learning Models

### 1. Logistic Regression

Used as the baseline classification model.

### 2. Random Forest Classifier

Ensemble learning method that improved prediction performance.

### 3. Decision Tree Classifier

Tree-based model for classification and interpretability.

---

## 📈 Exploratory Data Analysis

Visualizations performed:

* Survival count by gender
* Survival count by passenger class
* Age distribution of survivors

These visualizations help understand patterns influencing survival rates.

---

## 📋 Model Evaluation

Evaluation metrics used:

* Accuracy Score
* Confusion Matrix
* Classification Report

The models were trained using an 80-20 train-test split.

---

## 🚀 How to Run

### Clone the Repository

```bash
git clone https://github.com/your-username/Titanic.git
cd Titanic
```

### Install Dependencies

```bash
pip install pandas numpy scikit-learn matplotlib seaborn kaggle
```

### Run the Notebook

Open:

```bash
Titanic.ipynb
```

in Jupyter Notebook or Google Colab and execute all cells.

---

## 📤 Kaggle Submission

After training the model:

1. Load `test.csv`
2. Generate predictions using the Random Forest model
3. Create `submission.csv`
4. Upload the file to the Kaggle Titanic Competition

---

## 📁 Project Structure

```text
Titanic/
│
├── Titanic.ipynb
├── train.csv
├── test.csv
├── submission.csv
└── README.md
```

---

## 🎯 Future Improvements

* Hyperparameter tuning
* Cross-validation
* Feature engineering
* Ensemble methods
* XGBoost implementation
* Model deployment using Flask or Streamlit

---

## 👩‍💻 Author

**Ananya Nair**

Aspiring AI & Machine Learning Engineer passionate about data science, predictive analytics, and intelligent systems.

---

## ⭐ Acknowledgements

* Kaggle Titanic Competition
* Scikit-Learn Documentation
* Google Colab
* Open Source Machine Learning Community

If you found this project useful, consider giving it a ⭐ on GitHub.
