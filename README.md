# 🚗 SQL Vehicle Database Solutions

A collection of SQL Server solutions covering a wide range of database concepts using a Vehicle Database.

This repository contains **54 SQL problems and solutions** designed to strengthen SQL querying skills through practical exercises involving vehicles, manufacturers, fuel types, employees, and more.

---

## 📚 Topics Covered

### 🔹 Basic Queries
- SELECT statements
- Filtering with WHERE
- BETWEEN
- IN
- LIKE
- DISTINCT

### 🔹 Joins
- INNER JOIN
- LEFT JOIN
- Self JOIN
- Multi-table relationships

### 🔹 Aggregation
- COUNT()
- SUM()
- AVG()
- MIN()
- MAX()

### 🔹 Grouping & Filtering
- GROUP BY
- HAVING
- Aggregate analysis

### 🔹 Subqueries
- Scalar subqueries
- Derived tables
- Nested queries

### 🔹 SQL Views
- Creating master views
- Combining multiple related tables

### 🔹 Conditional Logic
- CASE statements
- Custom calculated columns

### 🔹 Date Functions
- GETDATE()
- YEAR()
- Vehicle age calculations

### 🔹 Advanced SQL Concepts
- EXISTS
- TOP
- Random ordering using NEWID()
- Percentage calculations
- Data classification

### 🔹 Self Join Exercises
- Employee / Manager relationships
- Hierarchical data queries

---

## 🗂 Problems Included

| Section | Topics |
|----------|---------|
| 1 | Create Vehicle Master View |
| 2-7 | Vehicle Statistics & Percentages |
| 8-19 | Make, Fuel Type & Drive Type Analysis |
| 20-30 | NULL Handling & CASE Statements |
| 31-42 | Vehicle Age & Engine Analysis |
| 43-50 | Manufacturers & Model Statistics |
| 51-54 | Employee Manager Relationships |

---

## 🎯 Skills Practiced

✔ Database Querying

✔ Data Analysis with SQL

✔ Reporting Queries

✔ Relational Database Design

✔ Aggregate Functions

✔ Performance-Friendly Filtering

✔ Business-Oriented SQL Questions

---

## 🏗 Database Tables Used

- VehicleDetails
- Makes
- MakeModels
- SubModels
- Bodies
- DriveTypes
- FuelTypes
- Employees

---

## 🚀 Sample Query

```sql
SELECT Makes.Make,
       COUNT(*) AS NumberOfVehicles
FROM VehicleDetails
JOIN Makes
ON VehicleDetails.MakeID = Makes.MakeID
GROUP BY Makes.Make
ORDER BY NumberOfVehicles DESC;
```

---

## 📈 What I Learned

Through solving these exercises, I practiced:

- Writing complex SQL queries
- Working with relational databases
- Building reports using aggregate functions
- Creating reusable SQL Views
- Using joins efficiently
- Solving real-world database problems

---

## 🛠 SQL Server Features Used

- Views
- Joins
- Subqueries
- Aggregate Functions
- CASE Expressions
- EXISTS
- GROUP BY
- HAVING
- ORDER BY
- TOP
- NEWID()

---

## ⭐ Repository Goal

This repository serves as a personal SQL practice collection and a reference for anyone learning SQL Server through hands-on exercises.

If you find it useful, feel free to ⭐ the repository.

---

SQL Learning Journey 🚀
## Author

👨‍💻 **Eslam Elmasry**
GitHub: **@eslammasry1**

---

<p align="center">
  Built as part of my SQL learning journey 🚀
</p>
