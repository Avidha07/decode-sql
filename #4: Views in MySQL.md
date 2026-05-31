# SQL Notes #5: Views in MySQL

## What is a View?

A **View** is a virtual table created from the result of an SQL query.

Unlike a normal table, a view does not store data separately. Instead, it stores the query definition and retrieves data from the original table whenever the view is accessed.

### Definition

> A View is a virtual table that displays data from one or more tables based on a predefined query.

---

## Syntax

```sql
CREATE VIEW view_name AS
SELECT column1, column2, ...
FROM table_name
WHERE condition;
```

---

## Example

Suppose we have a table named **Students**.

| StudentID | FirstName | LastName | EnrollmentDate |
| --------- | --------- | -------- | -------------- |
| 1         | Rahul     | Sharma   | 2025-01-10     |
| 2         | Priya     | Singh    | NULL           |
| 3         | Aman      | Verma    | 2025-02-15     |

Create a view for students who have enrolled:

```sql
CREATE VIEW ActiveStudents AS
SELECT StudentID,
       FirstName,
       LastName
FROM Students
WHERE EnrollmentDate IS NOT NULL;
```

---

## How to Use the View?

Instead of writing the complete query every time:

```sql
SELECT StudentID,
       FirstName,
       LastName
FROM Students
WHERE EnrollmentDate IS NOT NULL;
```

We can simply use:

```sql
SELECT * FROM ActiveStudents;
```

### Output

| StudentID | FirstName | LastName |
| --------- | --------- | -------- |
| 1         | Rahul     | Sharma   |
| 3         | Aman      | Verma    |

---

# Why Do We Use Views?

## Scenario

Assume the **Students** table contains **1000 records**.

Out of these records, we frequently need only:

* Students who have already enrolled.
* Students whose `EnrollmentDate` is **NOT NULL**.

Without a view, we would need to execute the same query repeatedly:

```sql
SELECT *
FROM Students
WHERE EnrollmentDate IS NOT NULL;
```

every time we need this data.

---

## Solution: Create a View

Create the view once:

```sql
CREATE VIEW ActiveStudents AS
SELECT *
FROM Students
WHERE EnrollmentDate IS NOT NULL;
```

After that, simply query the view:

```sql
SELECT * FROM ActiveStudents;
```

This makes the query reusable and reduces repetitive coding.

---

# Advantages of Views

## 1. Query Reusability

Write the query once and use it multiple times.

Instead of repeatedly writing:

```sql
SELECT *
FROM Students
WHERE EnrollmentDate IS NOT NULL;
```

simply use:

```sql
SELECT * FROM ActiveStudents;
```

---

## 2. Simplicity

Complex SQL queries can be hidden inside a view.

Users only need to query the view without worrying about the underlying query logic.

---

## 3. Better Readability

```sql
SELECT * FROM ActiveStudents;
```

is much easier to understand than a lengthy query containing multiple conditions and joins.

---

## 4. Security

Views can expose only selected columns.

Example:

```sql
CREATE VIEW StudentInfo AS
SELECT StudentID,
       FirstName,
       LastName
FROM Students;
```

Users can access student information without viewing sensitive columns.

---

## 5. Consistency

If multiple users require the same filtered data, everyone can use the same view and receive consistent results.

---

# Important Correction

## Incorrect Statement

> "View table is a temporary table."

This statement is incorrect.

## Correct Concept

A View is:

* Not a temporary table
* Not a physical table
* A virtual table

A view remains in the database until it is explicitly removed.

```sql
DROP VIEW ActiveStudents;
```

---

# Is a View Faster?

## Common Misconception

> "A View is always faster."

This is not necessarily true.

## Correct Understanding

Views mainly provide:

* Reusability
* Simplicity
* Security
* Better organization

In most cases, MySQL executes the underlying query whenever a view is accessed.

Therefore:

> Views are created primarily for convenience, abstraction, and code reusability, not necessarily for performance improvement.

---

# View vs Table

| View                         | Table                           |
| ---------------------------- | ------------------------------- |
| Virtual table                | Physical table                  |
| Stores query definition      | Stores actual data              |
| Requires very little storage | Requires storage space          |
| Data comes from base tables  | Data is stored directly         |
| Useful for repeated queries  | Used for permanent data storage |

---

# Quick Revision

### Create a View

```sql
CREATE VIEW ActiveStudents AS
SELECT *
FROM Students
WHERE EnrollmentDate IS NOT NULL;
```

### Access a View

```sql
SELECT * FROM ActiveStudents;
```

### Delete a View

```sql
DROP VIEW ActiveStudents;
```

---

# Key Points to Remember

* A View is a **virtual table**.
* A View stores the **query definition**, not the actual data.
* Views help avoid writing the same query repeatedly.
* Views improve readability, security, and consistency.
* Views are not temporary tables.
* Views are mainly used for convenience and abstraction rather than performance optimization.

---

# Practice Questions

1. What is the difference between a View and a Table?
2. Does a View store actual data? Why or why not?
3. How can Views improve database security?
4. What happens if the underlying table data changes after a View is created?
5. Can a View be created using multiple tables? Explain with an example.
