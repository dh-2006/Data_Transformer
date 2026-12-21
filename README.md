# Data Transformer 

## Project Overview
Data Transformer is a small SQL project based on a corporate data analysis system. It uses customer, order and employee information to practise SQL joins, subqueries, date functions, string functions, window functions and CASE expressions.

## Objective
The objective of this project is to learn how to retrieve, combine and transform data using SQL queries.

## Tools Used
- MySQL
- MySQL Workbench (or another MySQL editor)

## Database Tables

### 1. Customers
- CustomerID (Primary Key)
- FirstName
- LastName
- Email
- RegistrationDate

### 2. Orders
- OrderID (Primary Key)
- CustomerID (Foreign Key)
- OrderDate
- TotalAmount

### 3. Employees
- EmployeeID (Primary Key)
- FirstName
- LastName
- Department
- HireDate
- Salary

## How to Run
1. Open MySQL Workbench.
2. Open `Data_Transformer.sql`.
3. Run the complete script.
4. The script creates the database and tables, inserts sample records, and runs all 17 tasks.
5. Check the Result Grid for each query output.

## Project Links

Click the links below to open the project video or source code.

- ▶️ [![Watch Project Video](https://img.shields.io/badge/▶️_Watch_Project_Demo-blue?style=for-the-badge)](https://drive.google.com/file/d/12wYDmWXA-IaEQSniPXqjWL-UhmeKYkon/view?usp=sharing)
- 💻 [![Open Source Code](https://img.shields.io/badge/💻_View_Source_Code-green?style=for-the-badge)](https://github.com/dh-2006/Data_Transformer/blob/main/Data_Transformer.sql)

## Tasks Completed
1. INNER JOIN
2. LEFT JOIN
3. RIGHT JOIN
4. FULL OUTER JOIN using LEFT JOIN, RIGHT JOIN and UNION (MySQL workaround)
5. Subquery to find customers with orders above the average order amount
6. Subquery to find employees earning above average salary
7. Extract year and month from order date
8. Calculate date difference in days
9. Format order date
10. Combine first and last name
11. Replace a first name
12. Convert text to upper and lower case
13. Trim spaces from email
14. Calculate running order total
15. Rank orders by amount
16. Calculate discount using CASE
17. Categorize employee salaries using CASE

## Assumptions
- MySQL is used for this project.
- Sample records are added for practice because the assignment provides only a small sample dataset.
- Salary categories are assumed as: High = 60000 or more, Medium = 50000 to 59999.99, and Low = below 50000.
- Discount is calculated as 10% when the order amount is above 1000, 5% when it is above 500, and 0% otherwise.
- The discount column shows the discount amount, not the final payable amount.
- MySQL does not directly support FULL OUTER JOIN, so UNION of LEFT JOIN and RIGHT JOIN is used.

## Conclusion
In this project, I practised important SQL operations on three related tables. I learned how to join tables, use subqueries, work with dates and strings, calculate running totals, rank records and apply conditions with CASE.


