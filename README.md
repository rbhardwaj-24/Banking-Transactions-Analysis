📊 Banking Transactions Analysis Dashboard

📌 Overview
This project analyzes banking transaction data to understand cash inflows and outflows, transaction channel performance, and monthly net flow trends.
The analysis mimics a real-world banking analytics use case and presents insights through an interactive Tableau dashboard.

🛠 Tools & Technologies
Python (Pandas, NumPy) – data cleaning and preprocessing
SQL (SQLite via Jupyter Notebook) – exploratory data analysis
Tableau – dashboard creation and visual analytics
CSV – structured data storage

📁 Dataset Details
The project uses the following cleaned datasets:
customers_clean.csv – customer-level information
accounts_clean.csv – bank account details
transactions_clean.csv – deposit & withdrawal transactions
loans_clean.csv – loan amounts and loan status
Raw data was cleaned, standardized, and validated using Python before analysis.

❓ Business Questions Answered
Is money flowing into or out of the bank overall?
Which transaction channel handles the most money?
How does net cash flow change over time?
Which accounts contribute the most to withdrawals?

📊 Key Insights
The bank shows a positive net cash flow, with deposits exceeding withdrawals.
Online channels handle the highest transaction value.
Net flow varies monthly, showing seasonal behavior.
A small number of accounts drive a large share of transaction volume.

📈 Dashboard Highlights
Deposit vs Withdrawal comparison
Channel-wise transaction analysis
Monthly net flow trend
Currency formatted in ₹ (Billions)
Fixed dashboard layout to avoid resizing issues
📸 Screenshots of all sheets and the final dashboard are available in the screenshots/ folder.


🗂 Repository Structure
Banking-Transactions-Analysis
│
├── data/
│   ├── customers_clean.csv
│   ├── accounts_clean.csv
│   ├── transactions_clean.csv
│   └── loans_clean.csv
│
├── tableau/
│   └── Banking_Dashboard.twb
│
├── screenshots/
│   ├── sheet1.png
│   ├── sheet2.png
│   ├── sheet3.png
│   ├── sheet4.png
│   └── dashboard.png
│
└── README.md
