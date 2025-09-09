# COVID-19 Data Analysis with Pandas & Matplotlib

## 📌 Project Description
This project analyzes the COVID-19 dataset using **Pandas** for data manipulation and **Matplotlib/Seaborn** for visualizations.  
It demonstrates how to load, clean, analyze, and visualize real-world data.

Dataset Source: [COVID-19 GitHub Dataset](https://github.com/datasets/covid-19)

---

## 🎯 Objectives
- Load and explore a dataset using **pandas**.
- Perform **basic data analysis** such as grouping and descriptive statistics.
- Create **data visualizations** using matplotlib and seaborn.
- Summarize findings and insights.

---

## 📂 Dataset
- **File**: `countries-aggregated.csv`
- **Columns**:
  - `Date`: Date of observation
  - `Country`: Country name
  - `Confirmed`: Total confirmed cases
  - `Recovered`: Total recovered cases
  - `Deaths`: Total deaths

---

## 🛠 Tasks Performed

### Task 1: Load and Explore the Dataset
- Loaded CSV dataset from GitHub using pandas.
- Displayed first few rows with `.head()`.
- Checked dataset info, data types, and missing values.
- Converted date column to datetime.

### Task 2: Basic Data Analysis
- Computed summary statistics with `.describe()`.
- Grouped by date for global totals of cases and deaths.
- Identified top 10 countries with the highest confirmed cases.

### Task 3: Data Visualization
- **Line Chart**: Global confirmed & deaths over time.
- **Bar Chart**: Top 10 countries by confirmed cases.
- **Histogram**: Distribution of confirmed cases.
- **Scatter Plot**: Deaths vs confirmed cases.

### Findings
1. Global COVID-19 cases and deaths increased steadily over time.
2. The USA, Brazil, India, and Russia are among the most affected countries.
3. Distribution of confirmed cases is skewed — most countries had low cases, few had extremely high cases.
4. Positive correlation observed between confirmed cases and deaths.

---

## 🚀 How to Run
1. Install dependencies:
   ```bash
   pip install pandas matplotlib seaborn
   ```
2. Run the script or open in Jupyter Notebook.

---

## 📊 Sample Visualizations
- Global cases trend
- Top affected countries
- Case distributions
- Correlation plots

---

## ✅ Conclusion
This project demonstrates how **Python data analysis tools** can provide meaningful insights from a real-world health dataset.
