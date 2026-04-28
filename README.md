# Portfolio Risk Analytics and Monte Carlo Simulation using Python

This project uses real historical stock market data from Yahoo Finance to analyse portfolio performance, risk exposure, asset correlations, and future investment outcomes using Monte Carlo simulation.

The project applies core financial mathematics using **NumPy** and demonstrates how quantitative portfolio analysis can be performed using real-world stock data.

---

## Project Objective

The goal of this project was to build a portfolio analytics model that helps investors understand:

- Historical stock performance
- Portfolio returns
- Risk exposure
- Asset correlations
- Future portfolio value projections
- Potential profit/loss scenarios

---

## Stocks Analysed

This project uses historical data for:

- AAPL (Apple)
- MSFT (Microsoft)
- GOOGL (Google)

Time Period:

- 2023 – 2026

---

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- yFinance API
- Jupyter Notebook

---

## Project Workflow

### 1. Fetch Historical Stock Data

Historical stock prices were downloaded using Yahoo Finance API:

<img width="909" height="645" alt="image" src="https://github.com/user-attachments/assets/0a9809c8-aebe-4d90-9082-ba1289860456" />


### 2. Data Cleaning

Extracted closing prices and converted them into a NumPy array for analysis.

<img width="525" height="215" alt="image" src="https://github.com/user-attachments/assets/3926b5bc-1c93-40c7-a636-873d4bf0c245" />


### 3. Daily Return Calculation

Calculated historical daily returns using NumPy:
<img width="794" height="324" alt="image" src="https://github.com/user-attachments/assets/73e2c89f-d74b-4489-8729-cf255d8dd9e0" />


### 4. Expected Returns

Calculated average daily return for each stock:

<img width="814" height="167" alt="image" src="https://github.com/user-attachments/assets/882ce323-29e1-450e-8e21-4edbfdd3f3fd" />


### 5. Volatility Analysis

Measured stock volatility using standard deviation:

<img width="639" height="148" alt="image" src="https://github.com/user-attachments/assets/9cd369ee-ca91-40d1-8d38-23804141f453" />


### 6. Covariance Matrix

Measured how assets move together

### 7. Correlation Matrix

Measured relationships between stocks

<img width="795" height="367" alt="image" src="https://github.com/user-attachments/assets/797be905-7fa3-43df-8b3e-de4d2df77c95" />


### 8. Portfolio Return Calculation

Calculated weighted portfolio returns:

<img width="1288" height="657" alt="image" src="https://github.com/user-attachments/assets/b4e05553-2464-4eee-8e8c-fcb956e2d2c4" />
<img width="1367" height="724" alt="image" src="https://github.com/user-attachments/assets/83feb397-0e2b-4b08-a28c-282bbaf00509" />


### 10. Monte Carlo Simulation

Simulated 1000 possible future portfolio outcomes until 2030.
<img width="843" height="413" alt="image" src="https://github.com/user-attachments/assets/f1492b8c-b5c8-4f78-873e-58511ae861c4" />
<img width="1452" height="666" alt="image" src="https://github.com/user-attachments/assets/7e19d42e-3091-4043-99aa-c2c7ffabd70c" />
<img width="885" height="637" alt="image" src="https://github.com/user-attachments/assets/c91cdba3-1df1-4f7e-9c3c-e3627454d1fc" />
<img width="690" height="359" alt="image" src="https://github.com/user-attachments/assets/b8301f68-2117-4bd4-9baf-1d314e1d3fe7" />



This helped estimate:

- Worst-case portfolio value
- Median portfolio value
- Best-case portfolio value
- Future profit/loss potential

---

# Key Financial Metrics Used

- Daily Returns
- Expected Returns
- Standard Deviation
- Portfolio Return
- Portfolio Volatility
- Covariance Matrix
- Correlation Matrix
- Monte Carlo Simulation

---

# Key Learnings

Through this project I developed practical experience in:

- Financial data extraction
- Portfolio analytics
- Risk modelling
- Monte Carlo forecasting
- Quantitative finance concepts
- Python financial modelling

---

# Future Improvements

Potential upgrades for this project:

- Sharpe Ratio
- Efficient Frontier
- Value at Risk (VaR)
- Portfolio Optimization
- Streamlit dashboard deployment
- Real-time portfolio tracking

---

# Why This Project Matters

This project demonstrates practical application of:

- NumPy for finance
- Quantitative analysis
- Investment analytics
- Risk forecasting
- Real-world financial data modelling

It replicates the type of analytical work used in asset management, portfolio analytics, and quantitative finance roles.
