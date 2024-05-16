# VWAP Outlier Detection

Volume Weighted Average Price (VWAP)- A trading benchmark for average price

## Table of Contents

1. [Volume Weighted Average Price (VWAP)](#volume-weighted-average-price-vwap)
   - [What is VWAP?](#what-is-vwap)
   - [Calculation of VWAP](#calculation-of-vwap)
     - [Steps to Calculate VWAP](#steps-to-calculate-vwap)
     - [Example](#example)
2. [Interquartile Range (IQR) Method](#interquartile-range-iqr-method)
   - [Extract Trade Prices](#extract-trade-prices)
   - [Calculate Q1, Q3, and IQR](#calculate-q1-q3-and-iqr)
   - [Filter Out Outliers](#filter-out-outliers)
3. [Applications of VWAP](#applications-of-vwap)
4. [Limitations of VWAP](#limitations-of-vwap)

### What is VWAP?

VWAP (Volume Weighted Average Price) is a trading benchmark used by traders and analysts that gives the average price a security has traded at throughout the day, based on both volume and price. VWAP provides a more accurate measure of the average price of a security than a simple average price calculation, as it weights the price by the volume traded at each price level.

![Formula](https://github.com/mdshahjahanmiah/vwap-outlier-detection/blob/main/assests/Formula.png)

### Calculation of VWAP

The VWAP is calculated by taking the total value of trades (price multiplied by the volume) and dividing it by the total volume of trades over a specific period. The formula can be expressed as:


#### Steps to Calculate VWAP

1. **Collect Trade Data:** Gather the price and volume of each trade over the desired time period.
2. **Compute Cumulative Values:**
   - **Cumulative total value:** Sum of the products of price and volume for each trade.
   - **Cumulative total volume:** Sum of the volumes for each trade.
3. **Apply the Formula:** Divide the cumulative total value by the cumulative total volume to get the VWAP.

#### Example

Suppose you have the following trades:

| Time     | Price | Volume |
|----------|-------|--------|
| 10:01:00 | 100   | 200    |
| 10:02:00 | 102   | 150    |
| 10:03:00 | 101   | 300    |
| 10:04:00 | 103   | 250    |

To calculate the VWAP:

1. **Compute the total value of trades:**

   - Trade 1: \( 100 \times 200 = 20,000 \)
   - Trade 2: \( 102 \times 150 = 15,300 \)
   - Trade 3: \( 101 \times 300 = 30,300 \)
   - Trade 4: \( 103 \times 250 = 25,750 \)

   Total value: \( 20,000 + 15,300 + 30,300 + 25,750 = 91,350 \)

2. **Compute the total volume of trades:**

   Total volume: \( 200 + 150 + 300 + 250 = 900 \)

3. **Apply the VWAP formula:**
![](https://github.com/mdshahjahanmiah/vwap-outlier-detection/blob/main/assests/formula_calculation.png)


### Interquartile Range (IQR) Method

#### Extract Trade Prices

1. **Extract Trade Prices:** First, the function extracts the prices from the Trade objects into a slice of floats.
2. **Sort Prices:** The prices are sorted in ascending order. Sorting is necessary to calculate the quartiles correctly.

#### Calculate Q1, Q3, and IQR

1. **Q1:** (first quartile) is the median of the lower half of the sorted prices.
2. **Q3:** (third quartile) is the median of the upper half of the sorted prices.
3. **IQR (interquartile range)** is calculated as \( Q3 - Q1 \).

#### Filter Out Outliers

Trades are considered outliers if their prices are below \( Q1 - 1.5 \times IQR \) or above \( Q3 + 1.5 \times IQR \). The function loops through the trades and filters out the ones that fall outside this range.

### Applications of VWAP

1. **Trading Strategy:** Traders use VWAP to ensure they execute trades in line with the average market price, aiming to buy below the VWAP and sell above it.
2. **Performance Benchmark:** VWAP is used to assess the quality of trade executions. If the execution price is better than the VWAP, it indicates a good trade.
3. **Institutional Trading:** Large institutional traders use VWAP to minimize market impact when executing large orders.

### Limitations of VWAP

1. **Lagging Indicator:** VWAP is a lagging indicator, meaning it reflects past prices and volumes. It does not predict future price movements.
2. **Intraday Use:** VWAP is typically used for intraday analysis. Its relevance decreases over longer periods.
3. **Sensitivity to Outliers:** VWAP can be influenced by large trades (outliers), which might distort the average price.