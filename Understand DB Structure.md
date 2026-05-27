# Database Structure

A database structure refers to the design and organization of how data is stored, managed, and accessed in a database.

It includes:
- Schemas
- Tables
- Columns
- Rows
- Relationships between tables
- Constraints

---

# What is Database Structure?

A database structure defines how data is organized inside a database.

It helps in:
- Storing data properly
- Managing data efficiently
- Accessing data easily

---

# Main Components of Database Structure

## 1. Schema

A schema is the blueprint or overall design of the database.

It organizes related tables together.

### Example:
Ecommerce / Store Database

Schemas:
- Customers
- Products
- Orders Management

---

## 2. Tables

Tables store related data in rows and columns.

### Example Tables:
- User_Table
- Address_Table
- Product_Master
- Orders

---

## 3. Columns

Columns are the fields or attributes of the data.

### Example:

| ID | Name | Age | Course |
|----|------|-----|---------|

Columns:
- ID
- Name
- Age
- Course

---

## 4. Rows

Rows represent individual records.

### Example:

| ID | Name   | Age | Course |
|----|--------|-----|---------|
| 1  | Avidha | 24  | CS      |

This complete entry is one row/record.

---

# Ecommerce Database Example

## Customers Schema

Contains tables:
- User_Table
- Address_Table
- Payment_Tables

### User_Table Columns
- ID
- Name
- Address

---

## Products Schema

Contains tables:
- Product_Master
- Stock_Manage

### Product_Master Columns
- product_id
- details

---

## Orders Management Schema

Contains tables:
- Orders
- Shipping/Delivery

### Orders Table Columns
- order_id
- product_id
- qty
- price

---

# Relationships Between Tables

Tables are connected using IDs.

### Example:
- customer_id connects customer and payment table
- product_id connects products and orders

Relationships help data work together correctly.

---

# Constraints

Constraints are rules applied on tables.

### Examples:
- Primary Key → ID should be unique
- NOT NULL → Value cannot be empty

Constraints help maintain data accuracy and consistency.

---

# Final Flow

Database  
→ Schemas  
→ Tables  
→ Columns & Rows

Together, they define and store information systematically for easy access and manipulation.
