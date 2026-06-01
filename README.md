# Banking Dashboard - Power BI

## Project Overview

This project focuses on analyzing banking data using Power BI to help financial institutions understand customer behavior, monitor loans and deposits, and support better lending decisions. The dashboard provides insights into various banking metrics that can assist in reducing financial risk while approving loans.

## Problem Statement

Banks need to assess whether customers are likely to repay loans before approving them. This project uses data visualization and analytics to provide insights into customer profiles, loans, deposits, and banking relationships, enabling data-driven decision-making.

## Dataset

The dataset contains banking and customer-related information spread across multiple tables:

* Banking Relationship
* Clients - Banking
* Gender
* Investment Advisor
* Period

These tables are connected using primary and foreign keys to create a relational data model.

## Data Cleaning & Transformation

The following transformations were performed:

* Created **Engagement Timeframe** to categorize customer relationship duration with the bank.
* Created **Engagement Days** to calculate the number of days a customer has been associated with the bank.
* Created **Income Band** based on estimated income:

  * Low (< 100,000)
  * Mid (< 300,000)
  * High (> 300,000)
* Created **Processing Fees** based on the Fee Structure column.

## DAX Functions Used

### SUM

```DAX
Bank Deposit =
SUM('Clients - Banking'[Bank Deposits])
```

### DISTINCTCOUNT

```DAX
Total Clients =
DISTINCTCOUNT('Clients - Banking'[Client ID])
```

### SUMX

```DAX
Total Fees =
SUMX(
    'Clients - Banking',
    [Total Loan] * 'Clients - Banking'[Processing Fees]
)
```

### DATEDIFF

```DAX
Engagement Days =
DATEDIFF(
    'Clients - Banking'[Joined Bank],
    TODAY(),
    DAY
)
```

## Key Performance Indicators (KPIs)

* Total Clients
* Total Loan
* Bank Loan
* Business Lending
* Total Deposit
* Total Fees
* Bank Deposit
* Checking Account Amount
* Savings Account Amount
* Foreign Currency Amount
* Credit Card Balance
* Engagement Length

## Dashboard Pages

### Home Dashboard

Provides an overview of banking operations and customer information.

### Loan Analysis

Analyzes:

* Total Loans
* Bank Loans
* Business Lending
* Credit Card Balances
* Loan trends and distributions

### Deposit Analysis

Analyzes:

* Total Deposits
* Savings Accounts
* Checking Accounts
* Foreign Currency Accounts

### Summary Dashboard

A consolidated view of all important KPIs and banking metrics.

## Key Insights

* Private banks have a higher number of clients compared to other bank types.
* Customer engagement can be tracked through relationship duration with the bank.
* Loan distribution can be analyzed across different customer segments.
* Deposit patterns can be compared across multiple account types.
* Nationality-wise loan trends can be identified.
* Banks can use these insights to improve lending and customer acquisition strategies.

## Tools Used

* Power BI
* Power Query
* DAX
* Data Modeling
* Data Visualization

## Future Improvements

* Add machine learning models for loan default prediction.
* Develop customer risk scoring mechanisms.
* Integrate real-time banking data.
* Create automated alerts for high-risk customers.
* Add forecasting for loans and deposits.


