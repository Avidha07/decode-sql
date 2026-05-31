# SQL Notes #4: SQL Data Types & Data Definition Language (DDL)

## Overview

This repository contains detailed notes on **SQL Data Types** and **Data Definition Language (DDL)** commands in MySQL. These notes cover the fundamental concepts required to design database structures, define tables, and manage database objects effectively.

---

# Part 1: SQL Data Types

A **Data Type** defines the type of value that can be stored in a column.

## 1. Numeric Data Types

| Data Type    | Description                                 | Example               |
| ------------ | ------------------------------------------- | --------------------- |
| INT          | Integer (whole numbers)                     | age INT               |
| TINYINT      | Small integer (-128 to 127)                 | rating TINYINT        |
| SMALLINT     | Small integer (-32,768 to 32,767)           | score SMALLINT        |
| BIGINT       | Large integer beyond INT range              | population BIGINT     |
| DECIMAL(p,s) | Fixed-point number with precision and scale | price DECIMAL(10,2)   |
| NUMERIC(p,s) | Same as DECIMAL                             | balance NUMERIC(12,4) |
| FLOAT        | Floating-point number (single precision)    | average_score FLOAT   |
| DOUBLE       | Double precision floating-point number      | distance DOUBLE       |
| BIT          | Boolean-like value (1=True, 0=False)        | is_active BIT         |

### Understanding DECIMAL(p,s)

* **p (Precision)** = Total number of digits
* **s (Scale)** = Number of digits after the decimal point

Example:

```sql
DECIMAL(10,2)
```

Can store:

```text
99999999.99
```

(8 digits before decimal and 2 digits after decimal)

---

## 2. Character/String Data Types

| Data Type  | Description                   | Example           |
| ---------- | ----------------------------- | ----------------- |
| VARCHAR(n) | Variable-length string        | name VARCHAR(100) |
| CHAR(n)    | Fixed-length string           | code CHAR(5)      |
| TEXT       | Large text string             | description TEXT  |
| LONGTEXT   | Larger text storage than TEXT | comments LONGTEXT |

### Difference Between CHAR and VARCHAR

#### CHAR(n)

* Fixed length storage
* Unused space is padded automatically

Example:

```sql
CHAR(5)
```

Stored value:

```text
ABC
```

Database stores:

```text
ABC__
```

(remaining positions are filled with spaces)

#### VARCHAR(n)

* Variable length storage
* Uses only required space

Example:

```sql
VARCHAR(100)
```

Stores only the characters entered.

---

## 3. Date and Time Data Types

| Data Type | Description                 | Example                |
| --------- | --------------------------- | ---------------------- |
| DATE      | Stores date (YYYY-MM-DD)    | birthdate DATE         |
| TIME      | Stores time (HH:MM:SS)      | start_time TIME        |
| DATETIME  | Stores date and time        | created_at DATETIME    |
| TIMESTAMP | Tracks creation/update time | last_updated TIMESTAMP |
| YEAR      | Stores a 4-digit year       | join_year YEAR         |

---

## 4. Binary Data Types

| Data Type    | Description                        | Example                  |
| ------------ | ---------------------------------- | ------------------------ |
| BLOB         | Binary Large Object (images/files) | image BLOB               |
| BINARY(n)    | Fixed-length binary data           | image_data BINARY(256)   |
| VARBINARY(n) | Variable-length binary data        | file_data VARBINARY(500) |

---

## 5. Boolean Data Type

| Data Type | Description       | Example           |
| --------- | ----------------- | ----------------- |
| BOOLEAN   | TRUE/FALSE values | is_active BOOLEAN |

### Note

In MySQL:

```sql
BOOLEAN
```

is internally mapped to:

```sql
TINYINT(1)
```

Where:

```text
1 = TRUE
0 = FALSE
```

---

## 6. ENUM Data Type

Stores **one value** from a predefined list.

Example:

```sql
gender ENUM('Male','Female','Other')
```

Allowed values:

* Male
* Female
* Other

Only one value can be selected.

---

## 7. SET Data Type

Stores **multiple values** from a predefined list.

Example:

```sql
tags SET('Science','Math','History')
```

Possible values:

* Science
* Math
* History
* Science,Math
* Math,History
* Science,History

Multiple selections are allowed.

---

## 8. JSON Data Type

Stores JSON formatted data.

Example:

```sql
preferences JSON
```

Useful for storing:

```json
{
  "theme": "dark",
  "language": "English"
}
```

---

# Part 2: Data Definition Language (DDL)

## Definition

DDL (Data Definition Language) is used to define and manage database structures.

### Uses of DDL

* Create tables
* Create views
* Create indexes
* Create schemas
* Modify structures
* Delete structures

### Simple Definition

DDL creates the **blueprint of a database**.

---

# CREATE Command

Used to create:

* Databases
* Tables
* Views
* Indexes
* Functions
* Stored Procedures
* Triggers

## Creating a Database

```sql
CREATE DATABASE school;
```

## Creating a Table

```sql
CREATE TABLE table_name (
    column1 datatype,
    column2 datatype
);
```

Example:

```sql
CREATE TABLE Students (
    StudentID INT,
    FirstName VARCHAR(50)
);
```

### Why Data Types Matter

Data types ensure that only valid data can be stored in a column and help optimize storage and performance.

---

# Temporary Table vs View

| Temporary Table                          | View                 |
| ---------------------------------------- | -------------------- |
| Temporary                                | Permanent            |
| Exists only during session               | Exists until dropped |
| Stores data physically                   | Virtual table        |
| Automatically removed after session ends | Remains in database  |

---

# ALTER Command

## Definition

Used to modify existing database objects.

### Common Uses

* Add columns
* Remove columns
* Change data types
* Rename columns

---

## Add a Column

Syntax:

```sql
ALTER TABLE table_name
ADD column_name datatype;
```

Example:

```sql
ALTER TABLE Students
ADD PhoneNo INT;
```

### Interview Question

**Why is the new column added at the end instead of the beginning?**

By default, SQL appends newly added columns to the end of the table structure.

To place a column at a specific position in MySQL:

```sql
ALTER TABLE Students
ADD PhoneNo INT FIRST;
```

or

```sql
ALTER TABLE Students
ADD PhoneNo INT AFTER FirstName;
```

---

## Drop a Column

Syntax:

```sql
ALTER TABLE table_name
DROP COLUMN column_name;
```

Example:

```sql
ALTER TABLE Students
DROP COLUMN FatherName;
```

### Important Note

When dropping a column, the data type is not required because the column already exists.

---

## Rename a Column

Syntax:

```sql
ALTER TABLE table_name
RENAME COLUMN old_name TO new_name;
```

Example:

```sql
ALTER TABLE Students
RENAME COLUMN RollNo TO RollNumber;
```

---

## Modify a Column

### MySQL Syntax

```sql
ALTER TABLE table_name
MODIFY COLUMN column_name datatype;
```

Example:

```sql
ALTER TABLE Students
MODIFY COLUMN RollNumber VARCHAR(50);
```

### Note

MySQL Server uses MODIFY to change the datatype.
SQL Server uses ALTER to change the datatype.

---

# DROP Command

## Definition

Used to permanently delete:

* Tables
* Views
* Databases

Syntax:

```sql
DROP TABLE table_name;
```

Example:

```sql
DROP TABLE Students;
```

### Important

Once dropped:

* Structure is deleted
* Data is deleted
* Recovery is difficult without backups

---

# TRUNCATE Command

## Definition

Removes all records from a table while keeping the table structure intact.

Syntax:

```sql
TRUNCATE TABLE table_name;
```

### Difference Between DROP and TRUNCATE

| TRUNCATE          | DROP                   |
| ----------------- | ---------------------- |
| Removes all rows  | Removes table and data |
| Structure remains | Structure removed      |
| Faster operation  | Complete deletion      |

---

# RENAME Command

## Definition

Used to change the name of a database object.

Syntax:

```sql
RENAME TABLE old_name
TO new_name;
```

Example:

```sql
RENAME TABLE Students
TO StudentDetails;
```

---

# Quick Revision

## DDL Commands

| Command  | Purpose                      |
| -------- | ---------------------------- |
| CREATE   | Create database objects      |
| ALTER    | Modify existing objects      |
| DROP     | Delete objects permanently   |
| TRUNCATE | Remove all rows from a table |
| RENAME   | Change object names          |
| COMMENT  | Add comments/documentation   |

---

# Key Takeaways

* Data types determine what kind of data can be stored in a column.
* Choosing the correct data type improves performance and data integrity.
* DDL commands are used to create, modify, and remove database structures.
* ALTER is used for structural modifications.
* TRUNCATE removes data only, while DROP removes both structure and data.
* Views are permanent virtual tables, whereas temporary tables exist only for the current session.

---

## Author

**Avidha**
Associate System Engineer | Java | C++ | SQL | Linux | Backend Development
