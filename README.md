# Adult Income Classification using Machine Learning

## 📌 Project Overview
This project focuses on building a Machine Learning classification model to predict whether an individual's annual income exceeds **$50K** based on demographic and employment information from the Adult Income dataset. The project covers the complete machine learning workflow, including data exploration, preprocessing, feature engineering, handling class imbalance, model training, and performance evaluation.

## 📂 Dataset
- **Dataset:** Adult Income Dataset
- **Target Variable:** `income`
  - `<=50K`
  - `>50K`

## 📋 Project Workflow

### 1. Import Libraries
The notebook utilizes the following Python libraries:
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Imbalanced-learn (SMOTE)

### 2. Data Loading
- Load the dataset.
- Inspect data using `head()`, `info()`, and `shape`.

### 3. Exploratory Data Analysis (EDA)
The analysis includes:
- Checking missing values.
- Detecting duplicate records.
- Descriptive statistics.
- Income distribution.
- Age distribution.
- Hours-per-week distribution.
- Education vs Income.
- Gender vs Income.
- Marital Status vs Income.
- Correlation heatmap for numerical features.

### 4. Data Preprocessing
Data cleaning steps include:
- Replacing missing values represented by `"?"`.
- Removing missing and duplicate records.
- Dropping unnecessary columns such as `fnlwgt`.
- Splitting features and target variable.
- Performing Train-Test Split.

### 5. Feature Engineering
The preprocessing pipeline includes:
- Ordinal Encoding.
- One-Hot Encoding for categorical features.
- Standard Scaling for numerical features.

### 6. Handling Class Imbalance
The dataset is balanced using **SMOTE (Synthetic Minority Oversampling Technique)** to improve classification performance on the minority class.

### 7. Model Training
The notebook trains a **Logistic Regression** classifier to predict income categories.

### 8. Model Evaluation
The trained model is evaluated using:
- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC Score
- Confusion Matrix
- ROC Curve

### 9. Feature Importance
The project visualizes the most influential features using the Logistic Regression coefficients to better understand the factors affecting income prediction.

## 🛠️ Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Imbalanced-learn

## 📈 Results
The project successfully:
- Performs comprehensive exploratory data analysis.
- Cleans and preprocesses the dataset.
- Encodes categorical variables.
- Handles class imbalance using SMOTE.
- Builds a Logistic Regression classification model.
- Evaluates model performance using multiple metrics.
- Identifies the most significant features influencing income prediction.

## 🚀 How to Run
1. Clone the repository.
2. Install the required libraries:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn imbalanced-learn
   ```
3. Place the dataset (`adult.csv`) in the project directory.
4. Open the notebook.
5. Run all notebook cells sequentially.

## 📁 Project Structure
```
├── Walaa_day_10_task_2.ipynb
├── adult.csv
└── README.md
```

## 👩‍💻 Author
**Walaa Omar**  
