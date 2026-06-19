# Customer Segmentation EDA using Python

## Project Overview

This project performs Exploratory Data Analysis (EDA) on the **Mall Customers Dataset** to understand customer behavior patterns based on demographic and purchasing information.

The main goal of this analysis is to explore relationships between customer age, gender, annual income, and spending score, and identify potential customer segments that can be used for marketing strategies.

---

## Dataset

The dataset contains information about mall customers, including:

- Customer ID
- Gender
- Age
- Annual Income (k$)
- Spending Score (1-100)

The dataset is commonly used for practicing data analysis and customer segmentation techniques.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## Project Workflow

The analysis follows these steps:

### 1. Data Loading

Importing the dataset and understanding the structure of the data.

### 2. Data Exploration

Performed initial exploration:

- Dataset shape
- Data types
- Statistical summary
- Missing value analysis

### 3. Exploratory Data Analysis (EDA)

Different visualizations were created to understand customer characteristics:

### Age Distribution

The age distribution was analyzed to identify the main customer age groups.

**Insight:**
Most customers are concentrated in the young and middle-aged groups.

---

### Annual Income Distribution

Analyzed the distribution of customers across different income levels.

**Insight:**
Customers are distributed across various income categories with a concentration around middle-income groups.

---

### Spending Score Distribution

Studied customer spending behavior.

**Insight:**
Customers show different spending patterns, creating potential groups of low, medium, and high spenders.

---

### Gender Analysis

Compared the number of male and female customers.

**Insight:**
The dataset contains a slightly higher number of female customers.

---

### Age vs Spending Score

Analyzed the relationship between customer age and spending behavior.

**Insight:**
Age alone does not strongly determine customer spending behavior.

---

### Annual Income vs Spending Score

This is the most important visualization for customer segmentation.

**Insight:**
The scatter plot reveals different customer groups based on income and spending behavior.

---

### Pairplot Analysis

Used pairplot visualization to explore relationships between numerical features.

**Insight:**
Income and spending patterns create visible customer clusters.

---

### Correlation Heatmap

Analyzed correlations between numerical variables.

**Insight:**
Annual income and spending score have a weak correlation, showing that high-income customers do not always spend more.

---

## Key Findings

The analysis shows that customers can be grouped into different segments:

- Low Income - Low Spending Customers
- Low Income - High Spending Customers
- High Income - Low Spending Customers
- High Income - High Spending Customers

These insights can help businesses develop targeted marketing strategies.
