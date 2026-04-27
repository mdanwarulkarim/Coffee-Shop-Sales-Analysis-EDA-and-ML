# Coffee Shop Sales Analysis
### Exploratory Data Analysis and Machine Learning Project
<img width="1024" height="1536" alt="coffee ahop infograpic img" src="https://github.com/user-attachments/assets/c3b0c4a5-4dfe-4294-953b-3bacef135cb7" />

---

## Project Overview

This project performs a comprehensive Exploratory Data Analysis (EDA) and builds a predictive machine learning model on a real-world coffee shop sales dataset. The dataset contains **149,116 transactions** recorded across three New York City locations — Hell's Kitchen, Lower Manhattan, and Astoria — from January 1 to June 30, 2023.

The project answers five core business questions about peak hours, store performance, best-selling products, revenue contribution by category, and the impact of unit pricing. It concludes with a Linear Regression model that predicts transaction revenue with an R² score of **0.9362**.

This project was submitted as the Final EDA Project for **DSA5002 — Programming for Data Science**, Spring 2026, at East West University.

---

## Project Structure

```
project/
│
├── DSA5002_Final_EDA_Project_Improved.ipynb   # Main Jupyter Notebook
├── Coffee_Shop_Sales.xlsx                     # Dataset file
├── DSA5002_EDA_Report.pdf                     # Full project report (PDF)
└── README.md                                  # This file
```

---

## Dataset

| Property        | Detail                                      |
|-----------------|---------------------------------------------|
| Name            | Coffee Shop Sales                           |
| Source          | Maven Analytics                             |
| Records         | 149,116 transactions                        |
| Date Range      | January 1, 2023 to June 30, 2023            |
| Locations       | Hell's Kitchen, Lower Manhattan, Astoria    |
| Columns         | 11 original + 5 engineered features        |
| Missing Values  | None                                        |
| File Format     | Microsoft Excel (.xlsx)                     |

---

## Requirements

Make sure you have **Python 3.8 or higher** installed. Then install the required libraries using pip:

```bash
pip install pandas numpy matplotlib seaborn plotly scikit-learn openpyxl
```

Or install all at once from the requirements list:

```bash
pip install pandas>=1.5.0 numpy>=1.23.0 matplotlib>=3.6.0 seaborn>=0.12.0 plotly>=5.10.0 scikit-learn>=1.1.0 openpyxl>=3.0.10
```

---

## How to Run

**Step 1 — Clone or download the project files**

Place `DSA5002_Final_EDA_Project_Improved.ipynb` and `Coffee_Shop_Sales.xlsx` in the same folder.

**Step 2 — Launch Jupyter Notebook**

```bash
jupyter notebook
```

Or if you are using JupyterLab:

```bash
jupyter lab
```

**Step 3 — Open the notebook**

Open `DSA5002_Final_EDA_Project_Improved.ipynb` from the Jupyter interface.

**Step 4 — Run all cells**

Go to the menu and select **Kernel → Restart & Run All** to execute the entire notebook from top to bottom. All charts and outputs will be generated automatically.

> Make sure the dataset file `Coffee_Shop_Sales.xlsx` is in the same directory as the notebook before running.

---

## What the Notebook Covers

The notebook is organized into 12 sections:

| Section | Title |
|---------|-------|
| 1 | Library Setup and Imports |
| 2 | Data Loading and Initial Exploration |
| 3 | Data Integrity Check |
| 4 | Feature Engineering |
| 5 | Business Q1 — Peak Transaction Hours by Store |
| 6 | Business Q2 — Store Revenue Analysis |
| 7 | Business Q3 — Best-Selling Product Categories and Types |
| 8 | Business Q4 — Revenue Contribution by Product Category |
| 9 | Business Q5 — Unit Price Impact on Revenue and Quantity |
| 10 | Supplementary Analysis (Trend, Outliers, Heatmap, Pie, Histogram) |
| 11 | Machine Learning — Linear Regression Predictive Model |
| 12 | Conclusion and Business Recommendations |

---

## Key Results

- All three stores peak between **8 AM and 10 AM** — primarily morning commuter traffic
- **Hell's Kitchen** leads in total revenue at **$236,511** over six months
- **Lower Manhattan** has the highest average transaction value at **$4.81**
- **Coffee and Tea** are the top-selling and highest-revenue categories across all locations
- All stores show consistent **month-over-month revenue growth** from January to June
- Linear Regression model achieves **R² = 0.9362** and **RMSE = $0.76**
- **Transaction Quantity** is the strongest predictor of revenue (coefficient: 3.65)

---

## Tools and Libraries Used

- **Python** — Core programming language
- **Pandas** — Data loading, manipulation, and aggregation
- **NumPy** — Numerical operations and array handling
- **Matplotlib** — Static chart creation
- **Seaborn** — Statistical visualization
- **Plotly** — Interactive charts
- **scikit-learn** — Label encoding, train-test split, Linear Regression, evaluation metrics

---

## Course Information

| Item        | Detail                              |
|-------------|-------------------------------------|
| Course      | DSA5002 — Programming for Data Science |
| Semester    | Spring 2026                         |
| Institution | East West University                |
| Supervisor  | Dr. Pintu Chandra Shill             |

---

## Author

**Md Anwarul Karim** <br>
MS in DataScience <br>
East West University
