# Task-5-Exploratory-Data-Analysis-EDA
Exploratory Data Analysis (EDA) on the Titanic dataset using Python, Pandas, Matplotlib, and Seaborn. This project includes statistical exploration, visualizations (heatmap, pairplot, histogram, boxplot, scatterplot), observations, and a summary of findings to identify patterns, trends, relationships, and anomalies.
## Objective
The objective of this task is to perform **Exploratory Data Analysis (EDA)** on the **Titanic dataset** using Python. The main goal is to extract meaningful insights by performing statistical analysis and creating different visualizations to identify patterns, trends, relationships, and anomalies in the data.

## Tools Used
- Python
- Google Colab (Jupyter Notebook)
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Dataset
- Titanic Dataset (`train.csv`)

## Task Performed

### 1. Data Exploration
I started by loading the dataset using Pandas and explored the data using:
- `df.head()`
- `df.info()`
- `df.describe()`
- `df.value_counts()`
- `df.isnull().sum()`

This helped me understand the dataset, data types, missing values, and statistical summary.

### 2. Statistical Analysis
I analyzed different features such as:
- Passenger Class
- Gender
- Age
- Fare
- Survival Status

The statistical summary helped me understand the distribution of numerical values.

### 3. Data Visualization
I created different visualizations using **Matplotlib** and **Seaborn** to understand the data better.

The visualizations include:
- Correlation Heatmap (`sns.heatmap()`)
- Pair Plot (`sns.pairplot()`)
- Histogram
- Box Plot
- Scatter Plot
- Count Plot

These charts helped identify relationships, trends, distributions, and possible outliers in the dataset.

### 4. Observations
For every visualization, I wrote observations explaining what I found from the graph.

Some important observations are:
- Most passengers were between 20 and 40 years old.
- Female passengers had a higher survival rate than male passengers.
- First-class passengers had a better chance of survival than third-class passengers.
- Passengers with higher ticket fares were more likely to survive.
- The dataset contains missing values in the Age, Cabin, and Embarked columns.

## Summary of Findings
From this Exploratory Data Analysis, I found several useful insights:
- The dataset contains **891 rows** and **12 columns**.
- Missing values are mainly present in the **Age**, **Cabin**, and **Embarked** columns.
- Most passengers travelled in Third Class.
- Female passengers survived more often than male passengers.
- First-class passengers had the highest survival rate.
- Higher ticket fares were associated with better survival chances.
- The heatmap showed that Fare has a positive relationship with Survival, while Passenger Class has a negative relationship with Survival.
- The visualizations helped identify important patterns, trends, relationships, and anomalies in the dataset.

## Deliverables
- `Task5_EDA_Titanic.ipynb`
- `Task5_EDA_Report.pdf`
- `train.csv`
- `README.md`

## Outcome
This task helped me understand how to perform **Exploratory Data Analysis (EDA)** using Python. I learned how to use Pandas for statistical exploration and Matplotlib and Seaborn for data visualization. I also learned how to identify patterns, trends, relationships, and anomalies in a dataset and summarize the findings using visual and statistical analysis.
