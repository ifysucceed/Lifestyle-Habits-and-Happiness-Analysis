# 📊 Lifestyle Habits and Their Relationship with Happiness: Evidence from Mental Health Survey Data (2019–2024)

## Overview
This project explores the relationship between lifestyle behaviours and self-reported happiness using a mental health and lifestyle dataset. The analysis focuses on how **sleep duration** and **exercise levels** relate to happiness, using data handling and visualisation techniques in Python.

The goal of this project is to use advanced data‑handling methods and visualisation techniques to transform raw survey data into structured information and present it through clear, meaningful plots and tables.

---

## 🎯 Objectives
- Clean and preprocess real-world survey data
- Compute summary statistics using pandas
- Explore relationships between variables (sleep, exercise, happiness)
- Create clear, non-redundant visualisations
- Communicate findings through data storytelling

---

## 📂 Dataset Description
The dataset was sourced from Kaggle and contains self-reported information on mental health and lifestyle habits between 2019 and 2024.

### Key Variables Used:
- **Happiness Score** (1–10): individual measure of wellbeing
- **Sleep Hours**: Average hours of sleep per night
- **Exercise Level**: Categorical variable (Low, Moderate, High)
- **Stress Level**: Categorical variable (Low, Moderate, High)

### Data Processing:
- Missing values and columns were removed to ensure consistency
- Categorical variables were converted to numeric form:
  - Low = 1, Moderate = 2, High = 3
- Data was filtered to include only relevant variables for analysis

---

## 🛠️ Tools Used
- **Python**
- **pandas** – data cleaning and manipulation
- **NumPy** – numerical operations
- **matplotlib & seaborn** – data visualisation

---

## 📈 Analysis & Visualisations

The project includes three key visualisations, each designed to provide unique insights:

### 1. Distribution of Happiness Scores
- Histogram with Kernel Density Estimate (KDE)
- Shows overall spread and variability of happiness across individuals

### 2. Sleep Duration vs Happiness
- Scatter plot with regression line
- Shows relationship between sleep and happiness
- Reveals a weak positive trend with high variability

### 3. Exercise Level vs Happiness
- Bar chart showing mean happiness by exercise level
- Includes error bars (standard deviation)
- Demonstrates slight increase in happiness with higher exercise levels

---

## 📊 Summary Statistics

A summary table was generated using group-by aggregation:

| Exercise Level | Mean Happiness | Mean Stress | Mean Sleep | Sample Size |
|---------------|---------------|------------|-----------|------------|
| Low           | 5.29          | 1.97       | 6.46      | 1033       |
| Moderate      | 5.36          | 1.99       | 6.46      | 998        |
| High          | 5.55          | 2.04       | 6.51      | 969        |

---

## 🔍 Key Insights
- Happiness scores are widely distributed, indicating diverse wellbeing levels
- Sleep duration shows a **weak positive relationship** with happiness
- Higher exercise levels are associated with **higher average happiness**
- Variability within groups suggests that multiple factors influence wellbeing

---

## ⚠️ Limitations
- Data is self-reported and may include bias
- Relationships observed are correlational, not causal
- Other influencing factors (e.g. income, health conditions) are not included

---

## 📌 Conclusion
This project demonstrates how data handling and visualisation techniques can be used to uncover meaningful patterns in real-world data. It highlights the importance of combining statistical analysis with clear visual communication to support data-driven insights.

---


## Repository Structure

```text
Lifestyle-Habits-and-Happiness-Analysis/
│
├── data/
│   └── Mental_Health_Lifestyle_Dataset.csv      # Dataset used for the analysis
│
├── plots/
│   ├── figure1_happiness_distribution.png       # Distribution of happiness scores
│   ├── figure2_sleep_vs_happiness.png           # Relationship between sleep hours and happiness
│   └── figure3_avg_happiness_vs_Exercise_Level.png
│                                               # Average happiness by exercise level
│
├── .gitignore                                  # Files and folders ignored by Git
├── Lifestyle_Habits_&_Happiness_Analysis.ipynb # Jupyter Notebook containing the complete data analysis
├── Lifestyle_Habits_&_Happiness_Analysis.pdf   # Final project report
├── README.md                                   # Project documentation
└── requirements.txt                            # Python package dependencies
```

---

### Directory Description

| File/Folder | Description |
|-------------|-------------|
| **data/** | Contains the dataset used throughout the analysis. |
| **plots/** | Holds all figures generated during the exploratory data analysis and visualization. |
| **.gitignore** | Specifies files and folders that Git should ignore. |
| **Lifestyle_Habits_&_Happiness_Analysis.ipynb** | Jupyter Notebook containing the complete data cleaning, exploratory data analysis (EDA), visualization, statistical analysis, and code used in this project. |
| **Lifestyle_Habits_&_Happiness_Analysis.pdf** | Final written report summarizing findings, visualizations, and conclusions. |
| **README.md** | Provides project overview, setup instructions, repository structure, and usage information. |
| **requirements.txt** | Lists all Python libraries required to reproduce the analysis. |
