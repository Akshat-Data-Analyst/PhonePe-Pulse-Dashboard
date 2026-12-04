# PhonePe Pulse Data Visualization and Exploration

An interactive Power BI dashboard that explores digital payments in India
using PhonePe Pulse data from 2018 to 2022.

## Project Overview
The dashboard shows how much money people send, how many transactions
happen, and how many users join PhonePe across 36 states and union
territories. It uses a geo map, KPIs and growth metrics (YoY, QoQ, CAGR).

## Tools Used
- Power BI Desktop
- Power Query (data cleaning)
- DAX (measures)
- Data source: PhonePe Pulse

## Dataset
Six CSV files in the `data/` folder:

| File | What it has |
|------|-------------|
| aggregated_transaction.csv | Transactions by state and payment type |
| aggregated_user.csv | Users by state and mobile brand |
| map_transaction.csv | Transactions by state and district |
| map_user.csv | Registered users by state and district |
| top_transaction.csv | Top districts by transactions |
| top_user.csv | Top districts by users |

## Data Preparation
- Removed the extra index column from every table
- Cleaned state names (for example, `andaman-&-nicobar-islands` became
  `Andaman and Nicobar Islands`) so the map can read them
- Cleaned district names
- Created `DimState` and `DimPeriod` tables and linked all tables to them,
  so one slicer filters the whole report

## Dashboard Pages
1. **Overview** - KPI cards, state-wise geo map, quarterly trend, Top 10 states
2. **Transactions** - payment type mix, value by year, top 10 states by payment type, average ticket size
3. **Users** - registered users growth, top mobile brands, state-wise users map, transactions per user

## Key Measures (DAX)
- Total Transactions, Total Amount, Avg Transaction Value
- Registered Users (latest quarter, because the data is cumulative)
- YoY Growth %, QoQ Growth %, CAGR %
- Transactions per User

## Filters (Dropdowns)
Year, Quarter, State, Transaction Type, Mobile Brand [add any others you built]

## Key Insights
- Total transaction value is about 121 trillion rupees from about 72 billion transactions
- Value grew from 1.6 trillion (2018) to 64.3 trillion (2022), a CAGR of about 150.8%
- Growth is slowing: YoY was about 287% in 2019 and 85.7% in 2022
- Peer-to-peer payments are about 80% of total value
- Registered users grew from about 47 million (Q1 2018) to about 434 million (Q4 2022)
- Transactions per user rose from about 11 (2018) to about 91 (2022)
- Telangana, Maharashtra and Karnataka lead in transaction value

## Limitations
- Mobile brand data is available only up to Q1 2022
- Registered users are cumulative, so the dashboard uses the latest quarter

## Screenshots
![Overview](https://drive.google.com/file/d/1tQzXECQL5jygyeDnvJdKl04fDiwF3D4m/view?usp=sharing)
![Transactions](https://drive.google.com/file/d/1YWG-e1kOv9U_IrxEd5JK6ZMih0d6cd87/view?usp=sharing)
![Users](https://drive.google.com/file/d/1mOiC7u7ouj6fC5Di6DUzYtQKoiYG6hOw/view?usp=sharing)

## Video Walkthrough
https://drive.google.com/file/d/1HE8YbRzfRStTPpXNeYMWOipW3uUlf00n/view?usp=sharing

## How to Use
1. Download the repository
2. Open `PhonePe_Pulse_Dashboard.pbix` in Power BI Desktop
3. If asked, point the data source to the `data/` folder and click Refresh

## Author
Akshat Jain - linkedin.com/in/akshat-jain-a36a7b28b

## Acknowledgement
Data is from PhonePe Pulse. This is a learning project.
