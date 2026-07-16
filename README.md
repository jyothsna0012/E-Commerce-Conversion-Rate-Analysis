# INTERN ID :CITS6379
# 📊 E-Commerce Conversion Rate Analysis

## 📌 Project Overview

This project analyzes customer behavior on an e-commerce website to understand the factors that influence purchase decisions. Using Python, SQL, and Power BI, the analysis explores visitor behavior, conversion rates, traffic sources, and customer engagement to provide actionable business insights.

The project demonstrates an end-to-end data analytics workflow, including data cleaning, exploratory data analysis (EDA), business analysis, SQL querying, and interactive dashboard creation.

---

## 🎯 Objectives

* Analyze customer browsing behavior.
* Calculate the overall conversion rate.
* Identify factors that influence purchasing decisions.
* Compare new and returning visitors.
* Analyze monthly traffic and conversions.
* Evaluate bounce rate and exit rate.
* Build an interactive Power BI dashboard.
* Generate business recommendations based on insights.

---

## 🛠️ Tools & Technologies

* **Python**

  * Pandas
  * NumPy
  * Matplotlib
  * Plotly
* **SQL (MySQL)**
* **Power BI**
* **Jupyter Notebook**
* **Git & GitHub**

---

## 📂 Project Structure

```text
E-Commerce-Conversion-Analysis/
│
├── Dataset/
│   └── online_shoppers_intention.csv
│
├── Python/
│   └── analysis.ipynb
│
├── SQL/
│   └── queries.sql
│
├── PowerBI/
│   └── Ecommerce_Conversion.pbix
│
├── Images/
│   └── dashboard.png
│
├── README.md
│
└── requirements.txt
```

---

## 📊 Dataset

**Dataset:** Online Shoppers Purchasing Intention Dataset

The dataset contains over **12,000 online shopping sessions** and includes customer browsing behavior, visitor type, traffic information, product interactions, and purchase outcomes.

### Key Features

* Administrative Pages
* Administrative Duration
* Informational Pages
* Informational Duration
* Product Related Pages
* Product Related Duration
* Bounce Rates
* Exit Rates
* Page Values
* Special Day
* Month
* Operating System
* Browser
* Region
* Traffic Type
* Visitor Type
* Weekend
* Revenue (Purchase)

---

## 🧹 Data Preprocessing

* Loaded dataset using Pandas
* Checked data types
* Verified missing values
* Removed duplicate records
* Performed descriptive statistical analysis
* Prepared data for analysis and visualization

---

## 📈 Exploratory Data Analysis (EDA)

The project explores:

* Visitor distribution
* Purchase distribution
* Monthly website sessions
* Visitor types
* Traffic types
* Weekend vs weekday visits
* Region analysis
* Browser usage
* Operating system usage
* Product page interactions
* Bounce and exit rates

---

## 💼 Business Analysis

The analysis answers questions such as:

* What is the overall conversion rate?
* Which months have the highest conversions?
* Do returning visitors purchase more than new visitors?
* Does weekend traffic perform differently?
* Which traffic types contribute the most visitors?
* How do bounce rates affect purchases?
* How does time spent on product pages relate to conversions?
* Which regions perform best?

---

## 🗄️ SQL Analysis

Business queries include:

* Total sessions
* Total purchases
* Conversion rate
* Monthly sessions
* Monthly purchases
* Visitor type analysis
* Traffic type analysis
* Region analysis
* Bounce rate analysis
* Exit rate analysis

---

## 📊 Power BI Dashboard

The dashboard includes:

### KPI Cards

* Total Sessions
* Total Purchases
* Conversion Rate
* Average Bounce Rate
* Average Exit Rate
* Average Product Pages

### Visualizations

* Monthly Sessions
* Monthly Purchases
* Visitor Type Distribution
* Weekend Visits
* Traffic Type Analysis
* Region Analysis
* Bounce Rate by Revenue
* Exit Rate by Revenue
* Product Pages by Revenue

### Interactive Filters

* Month
* Visitor Type
* Weekend
* Traffic Type
* Region

---

## 📌 Key Insights

* Returning visitors generally show higher conversion rates than new visitors.
* Purchase behavior varies across different months.
* Higher engagement with product pages is associated with increased conversions.
* Sessions with lower bounce rates tend to result in more purchases.
* Traffic sources differ in their ability to convert visitors into customers.
* Regional differences can help businesses identify high-performing markets.

> **Note:** These insights should be updated based on your final analysis results.

---

## 🚀 Future Improvements

* Predict customer purchases using machine learning.
* Add customer segmentation.
* Perform A/B testing analysis.
* Build an interactive web dashboard using Streamlit.
* Deploy the project online.

---

## 📸 Dashboard Preview

Add your Power BI dashboard screenshot here after completing the dashboard.

```
Images/dashboard.png
```

---

## ▶️ How to Run

1. Clone the repository.
2. Install the required libraries:

```bash
pip install pandas numpy matplotlib plotly
```

3. Open the Jupyter Notebook:

```bash
jupyter notebook
```

4. Run all notebook cells.

5. Open the Power BI dashboard (`.pbix`) to explore the interactive visualizations.

If you found this project helpful, feel free to ⭐ the repository.
