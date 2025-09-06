# 🚢 Titanic Survival Prediction – Machine Learning Lab

This repository contains a **hands-on exercise** on predicting passenger survival from the famous **Titanic dataset** using Python and machine learning techniques.  
The lab walks through the entire ML pipeline: **data exploration, cleaning, feature engineering, modeling, and evaluation**.  

---

## 📂 Workflow Overview
The project is divided into steps that mirror a real ML workflow:

### 1. Data Loading & Exploration
- Load dataset (`train.csv`)  
- Inspect structure with `.head()`, `.info()`, `.describe()`  
- Identify numerical vs categorical features  

### 2. Data Cleaning
- Handle missing values:
  - Fill `Age` with median  
  - Fill `Embarked` with mode  
  - Drop `Cabin` (too many missing values)  
- Check duplicates and remove if necessary  

### 3. Exploratory Data Analysis (EDA)
- Survival distribution  
- Survival by Sex, Pclass, and Embarked  
- Age and Fare distributions  
- Correlation heatmap  

### 4. Feature Engineering
- Encode `Sex` into numeric values  
- Extract passenger **Title** from `Name`  
- Create new features:
  - `FamilySize` = `SibSp + Parch + 1`  
  - `IsAlone` = indicator if passenger was traveling alone  
- One-hot encode categorical variables (e.g., `Embarked`, `Title`)  
- Scale numerical features (`Age`, `Fare`, `FamilySize`)  

### 5. Train/Test Split
- Split dataset into training (80%) and testing (20%) sets  

### 6. Machine Learning Models
- **Logistic Regression**  
- **Decision Tree**  
- **Random Forest**  
- **Support Vector Machine (SVM)**  

### 7. Model Evaluation
- Accuracy, Precision, Recall, F1-score  
- Confusion Matrix & Classification Report  
- Compare performance across models  

---

## 🛠️ Setup Instructions

### 1. Clone the repository
```bash
git clone https://github.com/alki45/Titanic_Lab_exercise.git
cd Titanic_Lab_exercise
