# Crypto Sentiment Trader Analysis

## Overview
This project analyzes the relationship between Bitcoin market sentiment and trader performance using historical trading data and the Fear & Greed Index dataset.

The main objective of this project is to understand how market emotions such as Fear and Greed influence trading behavior, profitability, trading volume, and risk-taking patterns.

---

## Datasets Used

### 1. Historical Trader Data
The dataset contains trading activity information from Hyperliquid.

#### Columns Used
- Account
- Coin
- Execution Price
- Size Tokens
- Size USD
- Side
- Timestamp
- Direction
- Closed PnL

---

### 2. Fear & Greed Index Dataset

#### Columns Used
- timestamp
- value
- classification
- date

---

## Project Workflow

### 1. Data Preprocessing
- Converted timestamp columns into datetime format
- Extracted date from timestamp column
- Cleaned missing and inconsistent values

### 2. Data Merging
- Merged trader data with Fear & Greed Index data using the date column

### 3. Feature Engineering
Created additional features such as:
- Profit column from Closed PnL
- Profit/Loss indicator for trades

### 4. Exploratory Data Analysis
Performed analysis on:
- Profit distribution during Fear and Greed
- Buy vs Sell trading behavior
- Long vs Short positions
- Trading volume analysis
- Coin-wise profitability
- Top profitable traders

### 5. Data Visualization
Used various visualizations including:
- Boxplots
- Bar charts
- Count plots
- Histograms
- Correlation heatmaps
- Profit trend analysis

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn

---
