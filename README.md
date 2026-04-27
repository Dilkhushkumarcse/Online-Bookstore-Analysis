# Online Bookstore Analysis using SQL

## Overview

This project analyzes an online bookstore database using SQL.  
It includes database creation, table design, CSV data import, and business analysis queries.

The project helps understand sales performance, customer behavior, book inventory, and revenue trends.

## Project Structure

- `Online_Book_store.sql` → SQL script for database creation, tables, data import, and queries  
- `Books.csv` → Book details dataset  
- `Customers.csv` → Customer details dataset  
- `Orders.csv` → Order details dataset  

## Tools Used

- PostgreSQL
- CSV Files
- pgAdmin

## Tables Used

### Books

Stores book details:

- Book ID
- Title
- Author
- Genre
- Published Year
- Price
- Stock

### Customers

Stores customer information:

- Customer ID
- Name
- Email
- Phone
- City
- Country

### Orders

Stores sales transactions:

- Order ID
- Customer ID
- Book ID
- Order Date
- Quantity
- Total Amount

## Features

- Create bookstore database
- Import CSV files into SQL tables
- Perform basic SQL queries
- Perform advanced SQL analysis
- Analyze revenue and sales
- Track stock availability
- Understand customer purchase behavior

# Basic SQL Analysis

## 1. Retrieve all books in Fiction genre

![Query Output](images/1.png)

## Insight:

Fiction books are available in multiple titles and can be used to analyze customer interest.

## 2. Find books published after 1950

![Query Output](images/2.png)

## Insight:

Most books are modern publications, which may attract current readers.

## 3. List customers from Canada

![Query Output](images/3.png)

## Insight:

Canada has active customers, useful for country-level sales analysis.

## 4. Show orders placed in November 2023

![Query Output](images/4.png)

## Insight:

November sales can indicate festive or seasonal demand.

## 5. Retrieve total stock available

![Query Output](images/5.png)

## Insight:

Shows total inventory available in bookstore.

## 6. Most expensive book

![Query Output](images/6.png)

## Insight:

Premium books may generate high revenue with fewer sales.

## 7. Customers who ordered more than 1 quantity

![Query Output](images/7.png)

## Insight:

Bulk orders indicate strong demand or gifting behavior.

## 8. Orders above $20

![Query Output](images/8.png)

## Insight:

High-value orders help increase average order value.

## 9. List all genres

![Query Output](images/9.png)

## Insight:

Different genres help attract wider customer segments.

## 10. Book with lowest stock

![Query Output](images/10.png)

## Insight:

Low stock books may need immediate restocking.

## 11. Total revenue generated

![Query Output](images/11.png)

## Insight:

Shows overall business performance.

# Advanced SQL Analysis

## 12. Total books sold for each genre

![Query Output](images/12.png)

## Insight:

Best-selling genres can guide future inventory decisions.

## 13. Average Fantasy book price

![Query Output](images/13.png)

## Insight:

Helps compare pricing strategy of Fantasy category.

## 14. Customers with at least 2 orders

![Query Output](images/14.png)

## Insight:

Repeat customers are valuable for retention analysis.

## 15. Most frequently ordered book

![Query Output](images/15.png)

## Insight:

Popular books should be stocked more.

## 16. Top 3 expensive Fantasy books

![Query Output](images/16.png)

## Insight:

Premium Fantasy books target niche customers.

## 17. Total books sold by each author

![Query Output](images/17.png)

## Insight:

Best-performing authors can be promoted more.

## 18. Cities where customers spent above $30

![Query Output](images/18.png)

## Insight:

High-value customers are concentrated in these cities.

## 19. Highest spending customer

![Query Output](images/19.png)

## Insight:

Top customers can be targeted with loyalty rewards.

## 20. Remaining stock after fulfilling orders

![Query Output](images/20.png)

## Insight:

Helps monitor inventory after sales.

## Learning Outcomes

Through this project, I learned:

- SQL table creation
- Primary and foreign keys
- Joins
- Aggregate functions
- Group By and Having
- Sorting and filtering
- Business data analysis