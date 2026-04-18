# 🎓 Student Grading Dataset — EDA & Data Cleaning

> **Python data cleaning and exploratory analysis** on a 5,000-student academic dataset

![Python](https://img.shields.io/badge/Tool-Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557c?style=flat-square)
![Status](https://img.shields.io/badge/Status-Completed-success?style=flat-square)

---

## 📌 Project Overview

A complete **Exploratory Data Analysis (EDA)** and **Data Cleaning** project on the Students Grading Dataset — a rich academic dataset with **5,000 students** and **23 features**. The project covers missing value treatment, duplicate removal, statistical analysis, and data visualization using Python.

---

## 🎯 Objectives

- Understand the structure and quality of the dataset
- Handle missing values using appropriate statistical strategies
- Remove duplicate records
- Explore key distributions (Gender, Department)
- Export a clean, ready-to-use dataset

---

## 📂 Dataset

**File:** `Students_Grading_Dataset.csv`  
**Size:** 5,000 rows × 23 columns

| Column | Type | Description |
|--------|------|-------------|
| Student_ID | Object | Unique student identifier |
| First_Name | Object | Student first name |
| Gender | Object | Male / Female |
| Department | Object | Academic department |
| Assignments_Avg | Float | Average assignment score |
| Attendance (%) | Float | Class attendance percentage |
| Parent_Education_Level | Object | Parent's education background |
| ... | ... | 16 more academic features |

---

## 🔧 Steps Performed

### 1. Data Loading & Inspection
```python
import pandas as pd
df = pd.read_csv('Students_Grading_Dataset.csv')
df.info()         # 5,000 entries, 23 columns
df.isnull().sum() # Check missing values per column
```

### 2. Missing Value Treatment

| Column | Missing Values | Strategy | Reason |
|--------|---------------|----------|--------|
| `Assignments_Avg` | Yes | **Mean** | Numeric — symmetric distribution |
| `Attendance (%)` | Yes | **Median** | Numeric — resistant to outliers |
| `Parent_Education_Level` | Yes | **Mode** | Categorical — most frequent class |

```python
df['Assignments_Avg'].fillna(df['Assignments_Avg'].mean(), inplace=True)
df['Attendance (%)'].fillna(df['Attendance (%)'].median(), inplace=True)
df['Parent_Education_Level'].fillna(df['Parent_Education_Level'].mode()[0], inplace=True)
```

### 3. Mean vs. Median — Concept Demo

```python
import statistics as st

salaries = [5000, 5200, 5100, 5300, 100000]  # One outlier!

mean_value   = st.mean(salaries)    # 24,120 — heavily skewed by outlier
median_value = st.median(salaries)  # 5,200  — robust to outlier

print("Mean:", mean_value)    # 24120
print("Median:", median_value) # 5200
```

> **Lesson:** Always check for outliers before deciding between mean and median!

### 4. Duplicate Removal

```python
print(df.duplicated().sum())  # Count duplicates
df.drop_duplicates(inplace=True)
```

### 5. Export Clean Data

```python
df.to_csv('cleaned_dataset.csv', index=False)
```

### 6. Visualizations

#### Gender Distribution — Bar Chart
```python
import matplotlib.pyplot as plt

gender_counts = df['Gender'].value_counts()
plt.bar(gender_counts.index, gender_counts.values, color=['skyblue', 'lightpink'])
plt.title('Gender Distribution')
plt.xlabel('Gender')
plt.ylabel('Count')
plt.ylim(0, 3000)
plt.show()
```

#### Gender Distribution — Pie Chart
```python
plt.figure(figsize=(8, 6))
plt.pie(gender_counts, labels=gender_counts.index, autopct='%1.1f%%', colors=['red', 'green'])
plt.title('Gender Distribution')
plt.show()
```

#### Department Distribution
```python
dept_counts = df['Department'].value_counts()
plt.figure(figsize=(8, 6))
plt.bar(dept_counts.index, dept_counts.values, color=['skyblue', 'lightpink', 'lightblue', 'red'])
plt.title('Department Distribution')
plt.xlabel('Department')
plt.ylabel('Count')
plt.ylim(0, 2500)
plt.show()
```

---

## 📊 Key Findings

- 🧑‍🎓 Dataset contains **5,000 students** across multiple departments
- ⚠️ Missing values found in `Assignments_Avg`, `Attendance (%)`, and `Parent_Education_Level`
- ✅ All missing values handled with appropriate statistical strategies
- 🚫 Duplicate records identified and removed
- 📊 Gender distribution is relatively **balanced** between Male and Female
- 🏫 Department distribution shows variation in enrollment across departments

---

## 📁 Files in This Repository

```
student-grading-eda/
│
├── README.md
├── ezzat.ipynb              # Jupyter Notebook with full analysis
├── cleaned_dataset.csv      # Cleaned output dataset
└── requirements.txt         # Python dependencies
```

---

## ⚙️ Requirements

```
pandas
matplotlib
statistics
jupyter
```

Install with:
```bash
pip install pandas matplotlib jupyter
```

---

## 🚀 How to Run

```bash
# 1. Clone the repository
git clone https://github.com/mhmdezzat24/student-grading-eda.git

# 2. Install requirements
pip install -r requirements.txt

# 3. Launch Jupyter
jupyter notebook ezzat.ipynb
```

---

## 👤 Author

**Mohamed Ezzat Anwar** — Data Analyst  
📧 mhmdezzat24@gmail.com  
🔗 [LinkedIn](https://www.linkedin.com/in/mohamedezzat222/)
