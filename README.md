# 📈 Data-Driven Stock Analysis: Organizing, Cleaning, and Visualizing Market Trends

## 📌 Project Overview
This project focuses on analyzing the performance of Nifty 50 stocks over the past year using a data-driven analytics approach.  
The goal is to organize, clean, analyze, and visualize daily stock market data to uncover meaningful insights related to stock performance, volatility, market trends, and investment decision-making.

The project demonstrates an end-to-end analytics pipeline, from raw data preparation to statistical analysis, SQL storage, and insightful visualizations.

---

## 🎯 Problem Statement
To analyze daily stock market data containing:
- Open Price
- High Price
- Low Price
- Close Price
- Trading Volume

The objective is to process and analyze this data to identify top-performing and worst-performing stocks, measure volatility, understand cumulative returns, and provide market-level insights through visual analytics.

---

## 🧠 Business Use Cases
- Identify the **Top 10 Best-Performing (Green) Stocks** over the year
- Identify the **Top 10 Worst-Performing (Red) Stocks**
- Provide an **overall market summary** (green vs red stocks)
- Assist investors in identifying **growth-oriented and high-risk stocks**
- Analyze **volatility and price fluctuations** for risk assessment
- Support investment decisions using **data-driven insights**

---

## 🛠️ Tech Stack
### Programming Language
- Python

### Libraries
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SQLAlchemy
- Statistics (financial metrics)

### Database
- SQLite  
  *(Designed to be compatible with MySQL / PostgreSQL)*

### Visualization Tools
- Jupyter Notebook  
- Streamlit (conceptual)
- Power BI (conceptual)

---

## 📂 Project Structure
Stock-Performance-Analysis/
│
├── nifty50_stock_data.csv
├── stock_analysis.ipynb
├── stock_analysis.db
├── README.md

yaml
Copy code

---

## 🔄 Project Workflow
1. **Data Preparation**
   - Daily stock price data organized by symbol and date
   - Data validated for missing values and consistency

2. **Data Cleaning & Transformation**
   - Datatype standardization
   - Sorting by stock and date
   - Calculation of daily and yearly returns

3. **Statistical Analysis**
   - Yearly return calculation
   - Volatility measurement using standard deviation of daily returns
   - Cumulative return analysis for top-performing stocks

4. **Market Analysis**
   - Top gainers and losers identification
   - Green vs red stock classification
   - Average market price and volume computation

5. **Data Storage**
   - Cleaned and processed data stored in SQL database using SQLAlchemy

6. **Visualization**
   - Volatility bar charts
   - Cumulative return line charts
   - Correlation heatmap for stock prices

---

## 📊 Key Analyses Performed
- Top 10 Gainers and Losers (Yearly Return)
- Market Summary (Green vs Red Stocks)
- Volatility Analysis (Standard Deviation of Daily Returns)
- Cumulative Return Over Time
- Stock Price Correlation Analysis

---

## 📈 Key Insights
- Stocks with consistent positive yearly returns are suitable for long-term investment.
- High volatility stocks indicate higher risk but also higher opportunity.
- A majority of stocks show limited correlation, indicating diversification benefits.
- Market-level summaries provide quick insight into overall market sentiment.

---

## ⚠️ Note on Dataset
For evaluation purposes, the project is designed to handle both real and programmatically generated datasets.  
This ensures reproducibility and demonstrates the complete analytics workflow without dependency on live market data sources.

---

## 🚀 How to Run the Project
1. Clone the repository
2. Open the Jupyter Notebook file
3. Run all cells sequentially
4. Visualizations and analysis results will be displayed in the notebook

---

## 🎯 Conclusion
This project showcases strong analytical and problem-solving skills by applying Python, statistics, SQL, and visualization techniques to real-world financial data.  
It provides valuable insights into stock performance and market behavior, supporting data-driven investment decisions.

---

## 👤 Author
**Manimaran Arockiyadoss**  
Data Analytics Enthusiast
