Project Overview

This project is a Banking Database Management System designed to simulate real-world banking operations. The database is built using MySQL and powered by 7 core tables stored in CSV format. The project covers essential banking functionalities such as managing customers, accounts, transactions, loans, credit cards, branches, and ATMs.

The system demonstrates how banking data can be efficiently organized, queried, and analyzed using SQL.

📂 Dataset (CSV Tables)

The database is built from 7 CSV files, each representing a table:

Customers – Stores customer details such as ID, name, age, and personal info.

Accounts – Contains account details (account number, type, status, balance).

Transactions – Records all transactions (transaction ID, date, amount, type, description).

Loans – Tracks loan details (loan amount, interest rate, associated customer).

CreditCards – Includes credit card details (credit limit, balance, customer ID).

Branches – Information about bank branches (branch ID, location, etc.).

ATMs – ATM machine details linked with branches.

🚀 Features

Import CSV datasets into MySQL to simulate a full banking database.

Perform customer and account management operations.

Analyze transactions and loan records for financial insights.

Handle credit card details including limits and balances.

Manage branch and ATM data for organizational structure.

Use SQL queries to extract insights, trends, and reports.

🔧 Tech Stack

Database: MySQL

Data Source: 7 CSV files (uploaded in this repository)

Language: SQL (Structured Query Language)

Environment: Any SQL client (MySQL Workbench / phpMyAdmin / CLI)

📊 Example Use Cases

Find the total customers, accounts, and loans.

Retrieve top loan amounts or customers with multiple accounts.

Track transaction history by customer and account.

Identify credit card limit exceed cases.

Analyze branch and ATM distribution.

📥 Installation & Setup

Clone the repository:

git clone https://github.com/your-username/MyBankDB.git
cd MyBankDB


Import the CSV files into MySQL:

Create a database (MYBANKDB).

Load each CSV file as a table (CUSTOMERS, ACCOUNTS, etc.).

Start running SQL queries to analyze and manage the data.

📌 Future Enhancements

Build a frontend dashboard to visualize banking data.

Add Python/Flask/Django integration for API-based access.

Extend data with fraud detection & credit score simulation.

🤝 Contribution

Contributions are welcome! If you’d like to improve or extend this project:

Fork the repo

Create a new branch

Submit a pull request

