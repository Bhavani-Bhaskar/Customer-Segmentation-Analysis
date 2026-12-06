# Customer Segmentation Analysis Using RFM Analysis

An end-to-end customer analytics project that analyzes retail transaction data, applies **RFM (Recency, Frequency, Monetary) analysis** for customer segmentation, and presents actionable business insights through an interactive **Power BI dashboard**.

---

## 📌 Project Overview

Businesses generate large volumes of transactional data, but raw transaction records alone do not provide a clear understanding of customer value or purchasing behavior.

This project transforms retail transaction data into meaningful customer insights by performing:

* Data cleaning and preprocessing
* Feature engineering
* Exploratory Data Analysis (EDA)
* RFM analysis
* Customer segmentation
* Business intelligence and visualization

The final results are presented through an interactive Power BI dashboard that allows users to explore customer segments, revenue trends, product performance, and country-wise sales.

---

## 🎯 Objectives

The main objectives of this project are:

1. Clean and preprocess raw retail transaction data.
2. Explore customer purchasing behavior and sales patterns.
3. Calculate Recency, Frequency, and Monetary metrics for each customer.
4. Segment customers based on their purchasing behavior.
5. Identify high-value and at-risk customer groups.
6. Build an interactive Power BI dashboard.
7. Generate actionable business insights to support data-driven decision-making.

---

## 📊 Dataset

### Online Retail Dataset

The project uses the **Online Retail Dataset** containing transactional records from a UK-based online retail business.

**Source:** UCI Machine Learning Repository

Dataset:
https://archive.ics.uci.edu/dataset/352/online+retail

### Important Features

| Feature     | Description                       |
| ----------- | --------------------------------- |
| InvoiceNo   | Unique invoice/transaction number |
| StockCode   | Product identification code       |
| Description | Product description               |
| Quantity    | Number of units purchased         |
| InvoiceDate | Date and time of transaction      |
| UnitPrice   | Price per unit                    |
| CustomerID  | Unique customer identifier        |
| Country     | Customer's country                |

---

## 🛠️ Technologies Used

| Technology         | Purpose                           |
| ------------------ | --------------------------------- |
| Python             | Data processing and analysis      |
| Pandas             | Data cleaning and manipulation    |
| NumPy              | Numerical operations              |
| Matplotlib         | Data visualization                |
| Jupyter Notebook   | Development environment           |
| Microsoft Power BI | Interactive dashboard development |
| Microsoft Excel    | Dataset inspection                |
| DAX                | Power BI calculations             |

---

## 🔄 Project Workflow

```text
Raw Online Retail Dataset
          ↓
     Data Cleaning
          ↓
   Feature Engineering
          ↓
 Exploratory Data Analysis
          ↓
      RFM Analysis
          ↓
 Customer Segmentation
          ↓
   Power BI Dashboard
          ↓
    Business Insights
```

---

# 🧹 Data Cleaning

The raw dataset was cleaned and prepared before performing the analysis.

### Cleaning operations included:

* Handling missing Customer IDs
* Removing duplicate records
* Identifying and removing cancelled invoices
* Removing invalid or negative quantities
* Removing transactions with invalid unit prices
* Converting date fields into appropriate datetime formats
* Validating the cleaned dataset

These steps ensured that unreliable records did not affect the customer analysis.

---

# ⚙️ Feature Engineering

Additional features were created to support deeper analysis.

### Revenue

Revenue was calculated using:

```text
Revenue = Quantity × UnitPrice
```

### Additional Features

* Invoice Month
* Invoice Day
* Invoice Hour
* Revenue

These features were used for customer behavior analysis and Power BI visualizations.

---

# 📈 Exploratory Data Analysis

Exploratory Data Analysis was performed to understand the major patterns in the transaction data.

The analysis focused on:

* Monthly revenue trends
* Country-wise revenue
* Product performance
* Customer purchasing behavior
* Revenue distribution
* Transaction patterns

EDA helped identify important patterns before applying customer segmentation.

---

# 🎯 RFM Analysis

Customer segmentation was performed using the **RFM framework**.

### Recency

Measures how recently a customer made a purchase.

A lower recency value indicates that the customer purchased more recently.

### Frequency

Measures how frequently a customer made purchases.

A higher frequency generally indicates stronger customer engagement.

### Monetary

Measures the total amount spent by a customer.

A higher monetary value indicates greater customer contribution to revenue.

The three metrics were combined to generate RFM scores for each customer.

---

# 👥 Customer Segmentation

Based on RFM scores and purchasing behavior, customers were grouped into meaningful segments.

| Segment               | Description                                         |
| --------------------- | --------------------------------------------------- |
| 🏆 Champions          | Highly valuable and recently active customers       |
| 💙 Loyal Customers    | Customers with strong repeat-purchasing behavior    |
| 💰 Big Spenders       | Customers contributing high monetary value          |
| ⭐ Potential Loyalists | Customers showing potential for stronger engagement |
| 🆕 Recent Customers   | Customers with recent purchasing activity           |
| ⚠️ At Risk            | Customers showing signs of reduced engagement       |

These segments can help businesses develop targeted marketing and customer retention strategies.

---

# 📊 Power BI Dashboard

The processed customer segmentation data was imported into Microsoft Power BI to create an interactive business intelligence dashboard.

### Dashboard Features

* Total Revenue KPI
* Total Customers KPI
* Total Orders KPI
* Average Order Value KPI
* Revenue by Customer Segment
* Customer Count by Segment
* Monthly Revenue Trend
* Top Countries by Revenue
* Top Products by Revenue
* Country slicer
* Segment slicer
* Month slicer
* Drill-through analysis

### Dashboard Preview

![Customer Segmentation Dashboard](images/dashboard.png)

---

# 📌 Key Results

| KPI                 |     Result |
| ------------------- | ---------: |
| Total Revenue       |  **8.89M** |
| Total Customers     |  **4,338** |
| Total Orders        | **18,532** |
| Average Order Value | **479.56** |

### Key Business Insights

* **Champions** generated the highest segment revenue at approximately **4.4M**.
* **Loyal Customers** contributed approximately **2.2M** in revenue.
* The **United Kingdom** was the largest revenue-contributing country with approximately **7.3M**.
* **November** recorded the highest monthly revenue at approximately **1.16M**.
* RFM segmentation provides a structured way to identify high-value and at-risk customers.

---

# 💡 Business Value

The analysis can support businesses in:

* Identifying high-value customers
* Improving customer retention
* Designing targeted marketing campaigns
* Prioritizing customer engagement
* Understanding purchasing behavior
* Identifying revenue-driving segments
* Supporting data-driven decision-making

---

# 📁 Project Structure

```text
Customer-Segmentation-Analysis/
│
├── README.md
│
├── data/
│   ├── Cleaned_Online_Retail.csv
│   └── Customer_Segments.csv
│
├── notebooks/
│   └── Customer_Segmentation_Analysis.ipynb
│
├── dashboard/
│   └── Customer_Segmentation_Dashboard.pbix
│
├── images/
│   └── dashboard.png
│
└── requirements.txt
```

---

# 🚀 How to Run the Project

## 1. Clone the repository

```bash
git clone https://github.com/bhavani-bhaskar/Customer-Segmentation-Analysis.git
```

## 2. Navigate to the project

```bash
cd Customer-Segmentation-Analysis
```

## 3. Install the required Python libraries

```bash
pip install -r requirements.txt
```

## 4. Open the Jupyter Notebook

```bash
jupyter notebook
```

Open the notebook located in:

```text
notebooks/Customer_Segmentation_Analysis.ipynb
```

## 5. Power BI Dashboard

Open the `.pbix` file located in:

```text
dashboard/Customer_Segmentation_Dashboard.pbix
```

---

# 🔮 Future Scope

The project can be further extended by implementing:

### 1. Customer Churn Prediction

Machine learning models can be introduced to predict customers who are likely to stop purchasing.

### 2. Customer Lifetime Value

Customer Lifetime Value (CLV) can be calculated to estimate the long-term revenue contribution of individual customers.

### 3. Recommendation System

Product recommendation techniques can be implemented to provide personalized product suggestions.

### 4. Real-Time Analytics

The dashboard could be connected to continuously updated transaction data for near real-time customer monitoring.

### 5. Automated Customer Targeting

Customer segments could be integrated with marketing platforms to automate personalized campaigns.

---

# 👨‍💻 Author

**Bhavani Bhaskar**

B.Tech – Computer Science and Engineering
SRKR Engineering College

**Project:** Customer Segmentation Analysis
**Domain:** Data Analytics
**Internship:** Blackbucks

---

## 📜 License

This project was developed for educational and internship purposes.
