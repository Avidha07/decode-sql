
## Topic #3: Creating Databases and Tables in MySQL Workbench

---

# 1. Creating a Database

## Syntax

```sql
CREATE DATABASE database_name;
```

## Example

```sql
CREATE DATABASE school;
```

## Important Point

* Always end SQL queries with a semicolon (`;`).
* The semicolon indicates the end of a SQL statement.

---

# 2. Executing Queries in MySQL Workbench

After writing a query:

## Method 1

1. Select the query.
2. Click the **Run** button.

## Method 2

Select the query.

Press:

```text
Command + Enter   (Mac)
```

or

```text
Ctrl + Enter      (Windows)
```

---

# 3. Checking the Result

After executing:

```sql
CREATE DATABASE school;
```

You can check the output in the console.

## Expected Response

```text
1 row(s) affected
```

This indicates that the database was created successfully.

---

# 4. Dropping (Deleting) a Database

## Syntax

```sql
DROP DATABASE database_name;
```

## Example

```sql
DROP DATABASE school;
```

## Purpose

Removes the database permanently from the server.

## Expected Response

```text
0 row(s) affected
```

---

# 5. Error When Creating an Existing Database

Suppose you run:

```sql
CREATE DATABASE school;
```

again after it already exists.

## Error

```text
Error Code: 1007
Can't create database 'school';
database exists.
```

---

# 6. Avoiding the Above Error

## Syntax

```sql
CREATE DATABASE IF NOT EXISTS database_name;
```

## Example

```sql
CREATE DATABASE IF NOT EXISTS school;
```

## Result

The database will be created only if it does not already exist.

## Possible Response

```text
1 row(s) affected,
1 warning(s): 1007
Can't create database 'school';
database exists.
```

---

# 7. Creating Tables

Before creating tables, select the database in which the table should be stored.

## General Syntax

```sql
CREATE TABLE table_name (
    column1 datatype constraint,
    column2 datatype constraint,
    ...
    columnN datatype constraint
);
```

## Example: Student Table

### Correction Made

Your notes wrote **student** and **students** interchangeably. Consistency is important. Therefore, **students** is used throughout the notes.

```sql
CREATE TABLE students (
    ID INT,
    Name VARCHAR(100),
    Age INT,
    Course VARCHAR(200)
);
```

## Explanation

| Column | Datatype     | Purpose      |
| ------ | ------------ | ------------ |
| ID     | INT          | Student ID   |
| Name   | VARCHAR(100) | Student Name |
| Age    | INT          | Student Age  |
| Course | VARCHAR(200) | Course Name  |

---

# 8. USE Database Command

## Syntax

```sql
USE database_name;
```

## Purpose

When multiple databases exist on the server, MySQL needs to know which database you want to work with.

## Example

```sql
USE school;
```

After executing this command:

* All tables created afterward will belong to the **school** database.
* Data inserted afterward will be stored inside the selected database.

---

# 9. Example of Database Selection

## Create a Database

```sql
CREATE DATABASE store;
```

## Select It

```sql
USE store;
```

## Create a Table

```sql
CREATE TABLE teacher (
    ID INT,
    Name VARCHAR(200),
    Age INT,
    Subject VARCHAR(200)
);
```

## Important Understanding

Since:

```sql
USE store;
```

was executed first:

* The **teacher** table will be created inside the **store** database.
* It will **not** be created inside the **school** database.

---

# 10. Switching Back to Another Database

If you want to work again in the **school** database:

```sql
USE school;
```

Then create tables or insert data there.

---

# 11. Dropping a Table

## Syntax

```sql
DROP TABLE table_name;
```

## Example

```sql
DROP TABLE store;
```

## Correction

Your notes contain:

```sql
DROP TABLE store;
```

This is only correct if **store** is a table name.

If **store** is a database name, the correct command is:

```sql
DROP DATABASE store;
```

---

# 12. Inserting Data into a Table

## Syntax

```sql
INSERT INTO table_name
(column1, column2, ...)
VALUES
(value1, value2, ...);
```

## Example

```sql
INSERT INTO students
(ID, Name, Age, Course)
VALUES
(1, 'Avidha', 26, 'DSA');
```

## What Happens?

A new row is inserted into the **students** table.

| ID | Name   | Age | Course |
| -- | ------ | --- | ------ |
| 1  | Avidha | 26  | DSA    |

---

# 13. Viewing Table Data

## Method 1 (Workbench)

1. Expand the table from the left-side panel.
2. Right-click the table.
3. Select:

```text
Select Rows - Limit 1000
```

## Method 2 (SQL Query)

```sql
SELECT * FROM students;
```

## Meaning

* `*` = all columns
* `FROM students` = fetch data from students table

This displays all records stored in the table.

---

# 14. Types of SQL Commands

SQL commands are mainly divided into **five categories**.

---

## 1. DDL (Data Definition Language)

Used to define or modify database structures.

### Commands

```sql
CREATE
ALTER
RENAME
TRUNCATE
DROP
```

---

## 2. DQL (Data Query Language)

Used to retrieve data.

### Command

```sql
SELECT
```

---

## 3. DML (Data Manipulation Language)

Used to manipulate data stored in tables.

### Commands

```sql
INSERT
UPDATE
DELETE
```

---

## 4. DCL (Data Control Language)

Used to manage permissions and access control.

### Commands

```sql
GRANT
REVOKE
```

### Purpose

Give or remove permissions from users.

---

## 5. TCL (Transaction Control Language)

Used to manage transactions.

### Commands

```sql
START TRANSACTION
COMMIT
ROLLBACK
```

### Purpose

* **COMMIT** → Permanently save changes.
* **ROLLBACK** → Undo changes before commit.

---

# Corrections Found in the Notes

## Correction 1

❌ Incorrect

```sql
create database if not exist school;
```

✅ Correct

```sql
CREATE DATABASE IF NOT EXISTS school;
```

---

## Correction 2

❌ Incorrect

```sql
DROP TABLE store;
```

(if **store** is a database)

✅ Correct

```sql
DROP DATABASE store;
```

---

## Correction 3

Use one table name consistently.

Either:

```text
student
```

or

```text
students
```

Avoid switching between both names.

---

# Quick Revision Sheet

```sql
CREATE DATABASE school;

CREATE DATABASE IF NOT EXISTS school;

DROP DATABASE school;

USE school;

CREATE TABLE students(
    ID INT,
    Name VARCHAR(100),
    Age INT,
    Course VARCHAR(200)
);

INSERT INTO students
(ID, Name, Age, Course)
VALUES
(1, 'Avidha', 26, 'DSA');

SELECT * FROM students;

DROP TABLE students;
```

---

# Key Takeaways

* A database stores tables.
* `USE` selects the active database.
* `CREATE DATABASE` creates a new database.
* `CREATE TABLE` creates a table inside the selected database.
* `INSERT` adds records to a table.
* `SELECT` retrieves records from a table.
* `DROP TABLE` removes a table.
* `DROP DATABASE` removes an entire database.
* SQL commands are classified into DDL, DQL, DML, DCL, and TCL.

---

# Practice Questions

1. What is the difference between `DROP DATABASE` and `DROP TABLE`?
2. Why do we use the `USE` command before creating tables?
3. What happens if you execute `CREATE DATABASE school;` twice?
4. Which SQL category does the `SELECT` statement belong to and why?
5. What is the difference between `COMMIT` and `ROLLBACK` in TCL?
