# Titanic Exploratory Data Analysis (EDA)

##  Project Overview

This project performs Exploratory Data Analysis (EDA) on the Titanic dataset using Python.

The purpose of this analysis is to examine the dataset using descriptive statistics, identify trends and distributions, explore relationships between variables, detect outliers, and derive meaningful insights from the data.

This project was completed as part of the **CodSoft Data Analytics Internship – Task 2: Exploratory Data Analysis (EDA)**.

##  Objectives

* Examine the structure and features of the Titanic dataset.
* Calculate descriptive statistics.
* Analyze passenger survival patterns.
* Study relationships between gender, passenger class, age, fare, and survival.
* Identify outliers in numerical variables.
* Visualize important patterns using Matplotlib and Seaborn.
* Summarize the major findings from the analysis.

##  Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Jupyter Notebook
* VS Code

##  Project Structure

```text
Task2_EDA/
│
├── data/
│   └── titanic_cleaned.csv
│
├── visualizations/
│   ├── survival_distribution.png
│   ├── survival_by_gender.png
│   ├── survival_by_class.png
│   ├── age_distribution.png
│   └── fare_by_class.png
│
├── EDA_Titanic.ipynb
└── README.md
```

##  Dataset

The analysis uses the cleaned Titanic dataset produced during Task 1: Data Cleaning and Preprocessing.

The dataset contains information about Titanic passengers, including variables such as:

* Passenger class
* Gender
* Age
* Fare
* Survival status
* Number of siblings/spouses aboard
* Number of parents/children aboard
* Embarkation port

##  Exploratory Data Analysis

### 1. Overall Survival

The dataset contains **891 passengers**.

* Survived: **342 passengers**
* Overall survival rate: **38.38%**

The analysis shows that the majority of passengers did not survive.

### 2. Survival by Gender

The survival rate differed substantially between genders:

| Gender | Survival Rate |
| ------ | ------------: |
| Female |        74.20% |
| Male   |        18.89% |

Female passengers had a considerably higher survival rate than male passengers in this dataset.

### 3. Survival by Passenger Class

Passenger class also showed a strong relationship with survival:

| Passenger Class | Survival Rate |
| --------------- | ------------: |
| 1st Class       |        62.96% |
| 2nd Class       |        47.28% |
| 3rd Class       |        24.24% |

Passengers in higher classes had higher survival rates than passengers in lower classes.

### 4. Gender and Passenger Class

The combined analysis of gender and passenger class revealed further differences:

| Class | Gender | Survival Rate |
| ----- | ------ | ------------: |
| 1st   | Female |        96.81% |
| 1st   | Male   |        36.89% |
| 2nd   | Female |        92.11% |
| 2nd   | Male   |        15.74% |
| 3rd   | Female |        50.00% |
| 3rd   | Male   |        13.54% |

This indicates that survival patterns were influenced by both gender and passenger class.

### 5. Family Size

Family size was calculated using the number of siblings/spouses and parents/children aboard.

The analysis showed variation in survival rates across different family sizes. Some smaller family groups had higher survival rates than passengers traveling alone, while very large family groups showed lower survival rates.

### 6. Embarkation

The passengers were distributed across three embarkation ports:

| Port | Passengers |
| ---- | ---------: |
| S    |        646 |
| C    |        168 |
| Q    |         77 |

Survival patterns were also compared across these embarkation locations.

### 7. Age Distribution

A histogram was used to examine the distribution of passenger ages.

The analysis also identified **66 age outliers** using the Interquartile Range (IQR) method.

### 8. Fare Distribution and Outliers

Fare distribution was analyzed using histograms and box plots.

The IQR method identified **116 fare outliers**.

The box plot comparing fare across passenger classes also showed differences in fare distributions between classes.

### 9. Relationships Between Variables

A scatter plot was used to examine the relationship between passenger age and fare.

A correlation matrix was also created for the numerical variables to understand their relationships.

##  Visualizations

The project includes visualizations such as:

* Survival distribution
* Survival by gender
* Survival by passenger class
* Age distribution
* Fare distribution
* Fare by passenger class
* Age vs. fare
* Correlation heatmap
* Survival by family size
* Survival by embarkation port
* Survival by gender and passenger class

All visualizations are stored in the `visualizations` folder.

##  Key Findings

1. The overall survival rate was **38.38%**.
2. Female passengers had a much higher survival rate (**74.20%**) than male passengers (**18.89%**).
3. First-class passengers had the highest survival rate (**62.96%**).
4. Third-class passengers had the lowest survival rate (**24.24%**).
5. The combination of gender and passenger class revealed significant differences in survival.
6. The analysis detected **66 age outliers** and **116 fare outliers** using the IQR method.
7. Passenger fare distributions differed considerably across passenger classes.

##  Notebook

The complete analysis is available in:

`EDA_Titanic.ipynb`

The notebook contains the Python code, statistical analysis, visualizations, and outputs used to produce the findings presented in this report.

##  Author

Mohamed Riyas

##  Internship

**CodSoft – Data Analytics Internship**

**Task 2: Exploratory Data Analysis (EDA)**
