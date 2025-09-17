E-commerce Database Management System
Project Description
This repository contains the SQL script for a simple relational database designed to manage an e-commerce store. The database schema includes tables for customers, products, and orders, along with the necessary relationships to track purchases and inventory.

Features
Customers: Stores customer information with unique identifiers and email addresses.

Products: Manages product details, including price and stock quantity.

Orders: Records a history of customer purchases.

OrderDetails: A junction table that handles the many-to-many relationship between orders and products, tracking the quantity of each item purchased.

Constraints: Uses PRIMARY KEY, FOREIGN KEY, NOT NULL, and UNIQUE constraints to ensure data integrity.

Getting Started
Prerequisites
To use this database, you must have MySQL installed on your system.

Installation
Save the provided SQL code as a file named ecommerce_db.sql.

Open your MySQL client (e.g., MySQL Workbench, a terminal, etc.).

Execute the script to create the database and its tables. You can do this from the command line with the following command:

Bash

mysql -u your_username -p < ecommerce_db.sql
Note: You will be prompted to enter your MySQL password.

Database Schema
Table	Description	Relationships
Customers	Stores customer's name, email, and phone number.	One-to-Many with Orders
Products	Stores product's name, description, price, and stock.	One-to-Many with OrderDetails
Orders	Records the customer who placed the order and the order date.	One-to-Many with OrderDetails
OrderDetails	Links a specific order to a specific product and tracks the quantity.	Many-to-Many between Orders and Products
