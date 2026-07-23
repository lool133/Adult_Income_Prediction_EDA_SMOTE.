## Adult Income Classification using Machine Learning
📌 Project Overview

This project builds a Machine Learning classification model to predict whether an individual's annual income is greater than $50K or less than or equal to $50K using the Adult Income dataset.

The notebook includes data exploration, preprocessing, handling missing values and class imbalance, feature engineering, model training, and evaluation.

📂 Dataset

Dataset: Adult Income Dataset

Target Variable:

income
<=50K
>50K
🎯 Project Workflow
1. Import Libraries

The project uses:

NumPy
Pandas
Matplotlib
Seaborn
Scikit-learn
Imbalanced-learn (SMOTE)
2. Data Loading

The dataset is loaded using Pandas and inspected using:

head()
shape
info()
3. Exploratory Data Analysis (EDA)

The following analyses are performed:

Dataset information
Missing values detection
Duplicate checking
Statistical summary
Income distribution
Age distribution
Hours-per-week distribution
Education vs Income
Gender vs Income
Marital Status vs Income
Correlation Heatmap
4. Data Preprocessing

The preprocessing steps include:

Replacing "?" with NaN
Removing missing values
Removing duplicate rows
Dropping the fnlwgt column
Splitting features and target
Train/Test Split
5. Feature Encoding

Different encoding techniques are applied:

Ordinal Encoding
Education
One-Hot Encoding
Workclass
Marital Status
Occupation
Relationship
Race
Sex
Native Country
Standard Scaling
Numerical features
6. Handling Class Imbalance

The training data is balanced using:

SMOTE (Synthetic Minority Oversampling Technique)

This improves the model's ability to predict the minority class.

7. Model Training

The notebook trains a:

Logistic Regression Classifier
8. Model Evaluation

The model is evaluated using:

Accuracy
Precision
Recall
F1-score
ROC-AUC Score
Confusion Matrix
ROC Curve
9. Feature Importance

The notebook visualizes the most influential features affecting income prediction using the Logistic Regression coefficients.

📊 Technologies Used
Python
Pandas
NumPy
Matplotlib
Seaborn
Scikit-learn
Imbalanced-learn
📈 Results

The project successfully:

Explores the Adult Income dataset.
Cleans and preprocesses the data.
Encodes categorical variables.
Handles class imbalance using SMOTE.
Trains a Logistic Regression model.
Evaluates the model using multiple performance metrics.
Identifies the most important predictive features.
🚀 How to Run
Clone the repository.
Install the required libraries:
pip install pandas numpy matplotlib seaborn scikit-learn imbalanced-learn
Place the dataset (adult.csv) in the project directory.
Open the notebook.
Run all cells sequentially.
📁 Project Structure
├── Walaa_day_10_task_2.ipynb
├── adult.csv
├── README.md
👩‍💻 Author

Walaa Omar
