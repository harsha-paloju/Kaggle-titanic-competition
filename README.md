# 🚢 Titanic Survival Prediction using Logistic Regression

An end-to-end Machine Learning project built using the famous **Titanic: Machine Learning from Disaster** dataset from Kaggle.

This project demonstrates the complete machine learning workflow starting from data exploration and preprocessing to building a Logistic Regression model and generating predictions for Kaggle submission.

## 📊 Kaggle Result

- **Competition:** Titanic - Machine Learning from Disaster
- **Model Used:** Logistic Regression
- **Public Leaderboard Score:** **0.76555**

---

# 📁 Project Structure

```
Titanic-Survival-Prediction/
│
├── train.csv
├── test.csv
├── eda.ipynb
├── Result.csv
├── README.md
```

---

# 🚀 Project Workflow

## 1. Data Loading

- Loaded the training and testing datasets using Pandas.
- Explored dataset dimensions and data types.

---

## 2. Exploratory Data Analysis (EDA)

Performed exploratory analysis to understand the dataset:

- Distribution of passenger classes
- Survival count visualization
- Gender-wise survival analysis
- Age distribution
- Relationship between features and target variable

---

## 3. Data Preprocessing

The preprocessing steps include:

- Handling missing values
- Filling null values in the Age column
- Encoding categorical variables
- Converting text features into numerical representations
- Creating age groups
- One-hot encoding categorical features
- Selecting useful features for training

---

## 4. Feature Selection

The model was trained using processed features after removing unnecessary columns.

Examples of removed columns:

- Name
- Ticket
- SibSp
- Parch
- Fare
- Embarked

---

## 5. Model Building

Implemented **Logistic Regression** using Scikit-Learn.

```python
from sklearn.linear_model import LogisticRegression

model = LogisticRegression()
model.fit(X_train, y_train)
```

---

## 6. Prediction

Generated predictions on the unseen test dataset and exported the results into the required Kaggle submission format.

```python
result.to_csv("Result.csv", index=False)
```

---

# 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn
- Jupyter Notebook

---

# 📈 Machine Learning Algorithm

- Logistic Regression

The project uses Logistic Regression for binary classification to predict whether a passenger survived the Titanic disaster.

---

# 📚 Skills Demonstrated

- Exploratory Data Analysis (EDA)
- Data Cleaning
- Missing Value Handling
- Feature Engineering
- Data Encoding
- Data Visualization
- Logistic Regression
- Model Evaluation
- Kaggle Submission Workflow

---

# 🎯 Learning Outcome

This project helped me understand:

- How to approach a real-world machine learning problem
- The importance of data preprocessing
- Handling categorical and missing data
- Building a classification model from scratch
- Preparing predictions for Kaggle competitions

---

# 🔮 Future Improvements

- Use Pipeline for preprocessing and modeling
- Perform Hyperparameter Tuning
- Try Decision Trees and Random Forest
- Experiment with XGBoost and LightGBM
- Improve feature engineering for better leaderboard performance

---

# 🙌 Acknowledgements

Dataset provided by Kaggle:

**Titanic - Machine Learning from Disaster**

https://www.kaggle.com/competitions/titanic

---

# ⭐ If you found this project useful, consider giving it a Star!