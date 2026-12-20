 BANKING TRANSACTIONS ANALYSIS USING SQL SERVER

 1. Project Overview

The Banking Transactions Analysis project focuses on analyzing banking transaction data using SQL Server. The project examines deposit and withdrawal activities, transaction amounts, branch-wise performance, monthly trends, and customer transaction details.

 2. Aim

The main aim of this project is to analyze banking transaction data using SQL queries and identify useful patterns, trends, and insights that can support business decisions.

 3. Objectives

1. Analyze the total number of banking transactions.
2. Calculate total deposits and withdrawals.
3. Understand customer transaction details.
4. Analyze branch-wise transaction performance.
5. Identify monthly and yearly transaction trends.
6. Categorize transactions based on their amounts.
7. Compare deposit and withdrawal values across branches.
8. Apply SQL functions to extract meaningful information.

4. Tools and Technologies Used

1. Database: Microsoft SQL Server
2. Query Tool: SQL Server Management Studio (SSMS)
3. Language: SQL
4. Documentation: Notepad
5. Version Control: GitHub

 5. Dataset Description

The project uses a sample banking transaction dataset containing 50 records.

The dataset includes TransactionID, CustomerName, AccountNumber, TransactionType, Amount, TransactionDate, Branch, and Description.

The transactions belong to four branches: Chennai, Nellore, Hyderabad, and Bangalore. The dataset covers January 2026 to December 2026.

 6. Procedure

1. Created a database named BankingAnalysis.
2. Created a table named BankTransactions.
3. Inserted 50 sample transaction records.
4. Performed data exploration using SELECT, DISTINCT, WHERE, ORDER BY, TOP, BETWEEN, and IN.
5. Applied aggregate functions such as COUNT, SUM, AVG, MIN, and MAX.
6. Used GROUP BY and HAVING to perform grouped analysis.
7. Applied date functions to analyze monthly, yearly, and date-based transaction trends.
8. Applied string functions to format and extract transaction details.
9. Used CASE expressions to categorize transactions and compare branch-level values.
10. Interpreted the query results to identify business insights.

 7. Final Results and Key Findings

1. Total transactions analyzed: 50.
2. Total deposit transactions: 25.
3. Total withdrawal transactions: 25.
4. Total deposit amount: ₹5,96,000.
5. Total withdrawal amount: ₹1,15,500.
6. Total transaction amount: ₹7,11,500.
7. Average transaction amount: ₹14,230.
8. Highest transaction amount: ₹36,000.
9. Lowest transaction amount: ₹2,000.
10. Total branches analyzed: 4.
11. Total months analyzed: 12.
12. Chennai recorded the highest total transaction amount of ₹2,30,500.
13. Hyderabad recorded a total transaction amount of ₹2,16,500.
14. Bangalore recorded a total transaction amount of ₹1,50,000.
15. Nellore recorded the lowest total transaction amount of ₹1,14,500.
16. December recorded the highest monthly transaction amount of ₹97,000.
17. March recorded the lowest monthly transaction amount of ₹47,500.

8. Business Decisions and Recommendations

1. Chennai branch recorded the highest transaction amount. The branch should maintain its service quality and monitor transaction activity.
2. Nellore branch recorded the lowest deposit amount and the highest withdrawal amount. Further investigation is recommended to understand its transaction patterns.
3. Bangalore branch recorded the lowest transaction count. The bank can investigate customer activity and service usage.
4. Monthly transaction trends can help identify periods of higher and lower banking activity.
5. Branch-wise deposit and withdrawal comparisons can help management understand differences in transaction patterns.
6. Customer feedback and additional banking data should be collected to support more accurate business decisions.

9. Project Limitations

1. The dataset contains only 50 sample records.
2. The dataset uses fictional customer and transaction information.
3. The analysis covers only one year.
4. Each customer has only one transaction record, so repeat customer behaviour and retention cannot be analyzed.
5. The dataset does not include customer balances, income, account types, or customer feedback.
6. Deposits and withdrawals alone cannot determine branch profitability.
7. The findings are based on the available sample data and may not represent actual banking operations.

 10. Conclusion

This project provided practical experience in SQL Server and data analysis. It helped develop an understanding of data exploration, aggregate functions, date functions, string functions, grouping, filtering, and CASE expressions.

The analysis identified transaction patterns, branch-wise differences, and monthly trends. This project demonstrates the use of SQL queries to convert raw transaction data into meaningful business insights.

 11. Skills Demonstrated

1. SQL Server database creation and table management.
2. Data insertion and data exploration.
3. Aggregate functions and grouped analysis.
4. Date and string functions.
5. CASE expressions and conditional analysis.
6. Business interpretation of query results.
7. SQL project documentation and GitHub management.

12. Project Files

01_Database_and_Table_Creation.sql

02_Data_Insertion.sql

03_Data_Exploration.sql

04_Aggregate_Analysis.sql

05_Date_Function_Analysis.sql

06_String_Function_Analysis.sql

07_CASE_Expression_Analysis.sql
