# Employee Management Queries with SQL Self Join

<p align="center">
  Practical SQL exercises for mastering <b>Self Joins</b>, Manager Relationships, and Conditional Logic.
</p>

---

## Overview

This repository contains a set of SQL practice problems focused on handling **employee-manager relationships** using **Self Join**.

The goal is to understand how relational databases model hierarchical structures and how to query them efficiently.

---

## Problems Solved

### 1. Employees with their Managers

Retrieve all employees who have assigned managers.

✔ Uses `INNER JOIN`
✔ Shows employee details with manager names

---

### 2. Employees with or without Managers

Retrieve all employees, including those without managers.

✔ Uses `LEFT JOIN`
✔ Displays `NULL` when no manager exists

---

### 3. Replace Missing Managers

If an employee has no manager, assign the employee as their own manager.

✔ Uses `CASE WHEN`
✔ Handles `NULL` values elegantly

---

### 4. Employees Managed by Mohammed

Retrieve all employees whose direct manager is **Mohammed**.

✔ Filtering with `WHERE`
✔ Combines Self Join with conditions

---

## SQL Concepts Covered

* Self Join
* INNER JOIN
* LEFT JOIN
* CASE Statements
* Table Aliasing
* Filtering Data
* Handling NULL Values

---

## Database Structure

```sql id="x8r4p1"
Employees
---------
EmployeeID   INT
Name         VARCHAR
Salary       DECIMAL
ManagerID    INT
```

### Relationship:

* `EmployeeID` → Primary Key
* `ManagerID` → Foreign Key referencing `EmployeeID`

This creates a hierarchical structure inside the same table.

---

## Why This Project?

Understanding Self Joins is essential for:

* Organization charts
* Category trees
* Parent-child relationships
* Recursive data modeling

These exercises build strong SQL foundations for real-world systems.

---

## Author

👨‍💻 **Eslam Elmasry**
GitHub: **@eslammasry1**

---

<p align="center">
  Built as part of my SQL learning journey 🚀
</p>
