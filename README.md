# Online Book Store Database

## Project Overview
This project is a relational database developed using PostgreSQL to manage an online bookstore. It stores and manages book details, customer information, and order records.

## Tools & Technologies
- PostgreSQL
- pgAdmin 4
- SQL

## Project Structure
```text
Online-Book-Store-Database/
│
├── Online_Book_Store.sql
├── README.md
│
└── data/
    ├── Books.csv
    ├── Customers.csv
    └── Orders.csv
```

## Project Files
- `Online_Book_Store.sql` – SQL script containing database creation, table creation, and 20 SQL queries.
- `Books.csv` – Book details.
- `Customers.csv` – Customer information.
- `Orders.csv` – Customer order records.

## Key Learning Areas
- Database and table creation
- Primary keys and foreign keys
- Data importing
- Data retrieval
- Filtering and sorting
- Aggregate functions
- Joins and subqueries
- GROUP BY and HAVING clauses

## SQL Queries
This project contains 20 SQL queries:

- **11 Basic Queries** – Filtering, sorting, aggregate functions, and data retrieval.
- **9 Advanced Queries** – Joins, grouping, aggregate calculations, and subqueries.

## How to Run the Project
1. Install PostgreSQL and pgAdmin 4.
2. Create a database named `OnlineBookstore`.
3. Open pgAdmin 4 and connect to the `OnlineBookstore` database.
4. Open Query Tool.
5. Execute the `Online_Book_Store.sql` script to create the tables.
6. Import the CSV files from the `data` folder into their respective tables using pgAdmin's Import/Export Data option.
7. Execute the SQL queries to explore and analyse the bookstore data.

## Author
Varshitha
