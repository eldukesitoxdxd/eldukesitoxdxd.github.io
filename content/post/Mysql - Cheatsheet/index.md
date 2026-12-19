---
title: "MySQL Notes"
description: "MySQL notes: queries, commands and key concepts"
date: 2026-12-18T12:16:44Z
draft: false
license: false
image: banner.png
categories:
    - SQL
tags:
    - mysql
    - databases
    - htb
---

MySQL is an open-source relational database management system (RDBMS), widely used to store, organize and manage information efficiently. It is based on SQL (Structured Query Language), which lets you create, read, modify and delete data through statements called queries.

## Create a database

```sql
-- Creates a database named "test"
CREATE DATABASE test;
```

## Drop a database

```sql
-- Deletes the database named "test"
DROP DATABASE test;
```

## Create a table

```sql
-- Creates a table named "persons" with columns (attributes) of type int, varchar and date
CREATE TABLE persons (
    id int,
    name varchar(100),
    age int,
    email varchar(50),
    created date
);
```

```sql
-- NOT NULL: Forces the id field to always have a non-null value
CREATE TABLE persons2 (
    id int NOT NULL,
    name varchar(100) NOT NULL,
    age int,
    email varchar(50),
    created date
);
```

```sql
-- UNIQUE: Forces the id field to have different values
CREATE TABLE persons3 (
    id int NOT NULL,
    name varchar(100) NOT NULL,
    age int,
    email varchar(50),
    created datetime,
    UNIQUE(id)
);
```

```sql
-- PRIMARY KEY: Sets the id field as the primary key for future relationships
-- with other tables
CREATE TABLE persons4 (
    id int NOT NULL,
    name varchar(100) NOT NULL,
    age int,
    email varchar(50),
    created datetime,
    UNIQUE(id),
    PRIMARY KEY(id)
);
```

```sql
-- DEFAULT: Sets a default value for the created field, using the
-- current system date
-- CHECK: Forces the age field to be greater than or equal to 18
CREATE TABLE persons6 (
    id int NOT NULL,
    name varchar(100) NOT NULL,
    age int,
    email varchar(50),
    created datetime DEFAULT CURRENT_TIMESTAMP(),
    UNIQUE(id),
    PRIMARY KEY(id),
    CHECK(age>=18)
);
```

```sql
-- AUTO_INCREMENT: The id field is always incremented by 1 with each new insert
CREATE TABLE persons7 (
    id int NOT NULL AUTO_INCREMENT,
    name varchar(100) NOT NULL,
    age int,
    email varchar(50),
    created datetime DEFAULT CURRENT_TIMESTAMP(),
    UNIQUE(id),
    PRIMARY KEY(id),
    CHECK(age>=18)
);
```

## Drop a table

```sql
-- Deletes the table named "persons8"
DROP TABLE persons8;
```

## Alter table

```sql
-- ADD: Adds a new attribute surname to the "persons8" table
ALTER TABLE persons8
ADD surname varchar(150);
```

```sql
-- RENAME COLUMN: Renames the attribute surname to description in the "persons8" table
ALTER TABLE persons8
RENAME COLUMN surname TO description;
```

```sql
-- MODIFY COLUMN: Changes the data type of the description attribute in the "persons8" table
ALTER TABLE persons8
MODIFY COLUMN description varchar(250);
```

```sql
-- DROP COLUMN: Deletes the description attribute from the "persons8" table
ALTER TABLE persons8
DROP COLUMN description;
```

## Writing
### Insert

```sql
-- Inserts a record with id, name and surname into the "users" table
INSERT INTO users (user_id, name, surname) VALUES (8, 'María', 'López');

-- Inserts a record with name and surname into the "users" table
INSERT INTO users (name, surname) VALUES ('Paco', 'Pérez');

-- Inserts a record with a non-sequential id, name and surname into the "users" table
INSERT INTO users (user_id, name, surname) VALUES (11, 'El', 'Merma');
```

### Update
```sql
-- Sets the age to 21 for the record in the "users" table with id equal to 11
UPDATE users SET age = '21' WHERE user_id = 11;

-- Sets the age to 20 for the record in the "users" table with id equal to 11
UPDATE users SET age = '20' WHERE user_id = 11;

-- Sets the age and a date for the record in the "users" table with id equal to 11
UPDATE users SET age = 20, init_date = '2020-10-12' WHERE user_id = 11;
```

### Delete
```sql
-- Deletes the record from the "users" table with id equal to 11
DELETE FROM users WHERE user_id = 11;
```

## Practical example

| user_id | name    | surname  | age  | init_date  | email             |
|--------:|---------|----------|-----:|------------|-------------------|
| 1       | John    | Doe      | 25   | 2026-01-08 | johndoe@gmail.com |
| 2       | Sara    | NULL     | 20   | 2023-10-12 | sara@gmail.com    |
| 3       | Carlos  | Azaustro | 15   | NULL       | sara@gmail.com    |
| 4       | S4vitar | NULL     | NULL | NULL       | NULL              |
| 5       | Miriam  | Gonzáles | 15   | NULL       | miriam@gmail.com  |
| 6       | Martín  | Beta     | NULL | NULL       | NULL              |

## Reading
### Select
```sql
-- Gets all data from the "users" table
SELECT * FROM users;

-- Gets all names from the "users" table
SELECT name FROM users;

-- Gets all ids and names from the "users" table
SELECT user_id, name FROM users;
```

### Distinct

```sql
-- Gets all distinct rows from the "users" table
SELECT DISTINCT * FROM users;

-- Gets all distinct values of the age attribute from the "users" table
SELECT DISTINCT age FROM users;
```

### Where

```sql
-- Filters all data from the "users" table where age equals 15
SELECT * FROM users WHERE age = 15;

-- Filters all names from the "users" table where age equals 15
SELECT name FROM users WHERE age = 15;

-- Filters all distinct names from the "users" table where age equals 15
SELECT DISTINCT name FROM users WHERE age = 15;

-- Filters all distinct ages from the "users" table where age equals 15
SELECT DISTINCT age FROM users WHERE age = 15;
```

### Order by
```sql
-- Sorts all data from the "users" table by age (ascending by default)
SELECT * FROM users ORDER BY age;

-- Sorts all data from the "users" table by age in ascending order
SELECT * FROM users ORDER BY age ASC;

-- Sorts all data from the "users" table by age in descending order
SELECT * FROM users ORDER BY age DESC;

-- Gets all data from the "users" table with email equal to sara@gmail.com, sorted by age in descending order
SELECT * FROM users WHERE email='sara@gmail.com' ORDER BY age DESC;

-- Gets all names from the "users" table with email equal to sara@gmail.com, sorted by age in descending order
SELECT name FROM users WHERE email='sara@gmail.com' ORDER BY age DESC;
```

### Like
```sql
-- Gets all data from the "users" table whose email ends with "gmail.com"
SELECT * FROM users WHERE email LIKE '%gmail.com';

-- Gets all data from the "users" table whose email starts with "sara"
SELECT * FROM users WHERE email LIKE 'sara%';

-- Gets all data from the "users" table whose email contains an @
SELECT * FROM users WHERE email LIKE '%@%';
```

### NOT, AND, OR
```sql
-- Gets all data from the "users" table with email different from sara@gmail.com
SELECT * FROM users WHERE NOT email = 'sara@gmail.com';

-- Gets all data from the "users" table with email different from sara@gmail.com and age equal to 15
SELECT * FROM users WHERE NOT email = 'sara@gmail.com' AND age = 15;

-- Gets all data from the "users" table with email different from sara@gmail.com or age equal to 15
SELECT * FROM users WHERE NOT email = 'sara@gmail.com' OR age = 15;
```

### Limit
```sql
-- Gets the first 3 rows from the "users" table
SELECT * FROM users LIMIT 3;

-- Gets the first 2 rows from the "users" table with email different from sara@gmail.com or age equal to 15
SELECT * FROM users WHERE NOT email = 'sara@gmail.com' OR age = 15 LIMIT 2;
```

### Null
```sql
-- Gets all data from the "users" table where email is null
SELECT * FROM users WHERE email IS NULL;

-- Gets all data from the "users" table where email is not null
SELECT * FROM users WHERE email IS NOT NULL;

-- Gets all data from the "users" table where email is not null and age equals 15
SELECT * FROM users WHERE email IS NOT NULL AND age = 15;

-- Gets the name, surname and age from the "users" table, showing 0 when age is null
SELECT name, surname, IFNULL(age, 0) AS age FROM users;
```

### Min, Max
```sql
-- Gets the lowest value of the age field in the "users" table
SELECT MIN(age) FROM users;

-- Gets the highest value of the age field in the "users" table
SELECT MAX(age) FROM users;
```

### Count
```sql
-- Counts how many rows the "users" table has
SELECT COUNT(*) FROM users;

-- Counts how many rows have a non-null value in the age field of the "users" table
SELECT COUNT(age) FROM users;
```

### Sum
```sql
-- Adds up all values of the age field in the "users" table
SELECT SUM(age) FROM users;
```

### Avg
```sql
-- Gets the average age in the "users" table
SELECT AVG(age) FROM users;
```

### In

```sql
-- Gets all data from the "users" table with name equal to carlos or sara
SELECT * FROM users WHERE name IN ('carlos', 'sara');
```

### Between

```sql
-- Gets all data from the "users" table with age between 20 and 30
SELECT * FROM users WHERE age BETWEEN 20 AND 30;
```

### Alias
```sql
-- Sets the alias 'Programming start date' for the init_date column
SELECT name, init_date AS 'Programming start date' FROM users WHERE name = 'carlos';
```

### Concat
```sql
-- Concatenates the name and surname fields into a single column
SELECT CONCAT('Name: ', name, ', Surname: ', surname) FROM users;

-- Concatenates the name and surname fields into a single column and sets the alias 'Full name'
SELECT CONCAT('Name: ', name, ', Surname: ', surname) AS 'Full name' FROM users;
```

### Group by
```sql
-- Groups the results by distinct age
SELECT MAX(age) FROM users GROUP BY age;

-- Groups the results by distinct age and counts how many records exist for each one
SELECT COUNT(age), age FROM users GROUP BY age;

-- Groups the results by distinct age, counts how many records exist for each one and sorts them
SELECT COUNT(age), age FROM users GROUP BY age ORDER BY age ASC;

-- Groups the results by distinct age greater than 15, counts how many records exist for each one and sorts them
SELECT COUNT(age), age FROM users WHERE age > 15 GROUP BY age ORDER BY age ASC;
```

### Having
```sql
-- Counts the rows with a non-null age in the "users" table, only if that count is greater than 3
SELECT COUNT(age) FROM users HAVING COUNT(age) > 3;

-- Returns the products whose total quantity sold is greater than 10
SELECT product, SUM(quantity) FROM sales GROUP BY product HAVING SUM(quantity) > 10;
```

#### Having example

| product | quantity |
|---------|----------|
| A       | 5        |
| A       | 3        |
| B       | 2        |
| B       | 10       |

> [!TIP]
> Use it when you need to set conditions on aggregate functions.

### Case

```sql
-- Gets all data from the "users" table and shows a different text depending on the age value
SELECT *,
CASE
    WHEN age > 18 THEN 'Adult'
    WHEN age = 18 THEN 'Just turned 18'
    ELSE 'Minor'
END AS 'Is adult?'
FROM users;

-- Gets all data from the "users" table and shows a boolean value depending on the age value
SELECT *,
CASE
    WHEN age > 17 THEN True
    ELSE False
END AS 'Is adult?'
FROM users;
```

## Relationships

```sql
-- The user_id field of the "dni" (national ID) table is a foreign key to the primary key user_id of the "users" table
-- (A user can only have one ID. An ID can only belong to one user)
CREATE TABLE dni(
    dni_id int AUTO_INCREMENT PRIMARY KEY,
    dni_number int NOT NULL,
    user_id int,
    UNIQUE(dni_id),
    FOREIGN KEY(user_id) REFERENCES users(user_id)
);
```

> [!NOTE]
> For (1:1) relationships -> The foreign key goes in the dependent table.

```sql
CREATE TABLE companies(
    company_id int AUTO_INCREMENT PRIMARY KEY,
    name varchar(100) NOT NULL
);

ALTER TABLE users
ADD company_id int;

-- The company_id field of the "users" table is a foreign key to the primary key company_id of the "companies" table
-- (An employee (user) can only have one company, but a company can have many employees (users))
ALTER TABLE users
ADD CONSTRAINT fk_companies
FOREIGN KEY(company_id) REFERENCES companies(company_id);
```

> [!NOTE]
> For (1:N) relationships -> The foreign key always goes on the N (many) side.

```sql
CREATE TABLE languages(
    language_id int AUTO_INCREMENT PRIMARY KEY,
    name varchar(100) NOT NULL
);

-- The user_id and language_id fields of the junction table "users_languages" are foreign keys to the
-- primary keys user_id of the "users" table and language_id of the "languages" table
-- A user can know many languages. A language can be known by many users.
CREATE TABLE users_languages(
    users_language_id int AUTO_INCREMENT PRIMARY KEY,
    user_id int,
    language_id int,
    FOREIGN KEY(user_id) REFERENCES users(user_id),
    FOREIGN KEY(language_id) REFERENCES languages(language_id),
    UNIQUE (user_id, language_id)
);
```

> [!NOTE]
> For (N:M) relationships -> A junction table with FKs to both tables.

## JOIN
### INNER JOIN

```sql
-- Gets the data of users who have an ID
SELECT * FROM users
INNER JOIN dni
ON users.user_id = dni.user_id;

-- Gets the name and ID number of users who have an ID, sorted by age
SELECT name, dni_number FROM users
JOIN dni
ON users.user_id = dni.user_id
ORDER BY age ASC;

-- Gets the data of users who have a company
SELECT * FROM users
JOIN companies
ON users.company_id = companies.company_id;

-- Gets the data of companies that have users
SELECT * FROM companies
JOIN users
ON users.company_id = companies.company_id;

-- Gets user names along with the languages they know
SELECT users.name, languages.name
FROM users_languages
JOIN users ON users_languages.user_id=users.user_id
JOIN languages ON users_languages.language_id=languages.language_id;
```

> [!TIP]
> The ON clause of a JOIN usually links the PK with the FK.

### LEFT JOIN
```sql
-- Gets the data of all users along with their ID (whether they have one or not)
SELECT * FROM users
LEFT JOIN dni
ON users.user_id = dni.user_id;

-- Gets the name of all users along with their ID (whether they have one or not)
SELECT name, dni_number FROM users
LEFT JOIN dni
ON users.user_id = dni.user_id;

-- Gets all IDs along with their user's name (whether they have one or not)
SELECT name, dni_number FROM dni
LEFT JOIN users
ON users.user_id = dni.user_id;

-- Gets the name of all users along with their languages (whether they have any or not)
SELECT users.name, languages.name
FROM users
LEFT JOIN users_languages ON users.user_id=users_languages.user_id
LEFT JOIN languages ON users_languages.language_id=languages.language_id;
```

### RIGHT JOIN
```sql
-- Gets all IDs along with their user (whether they have one or not)
SELECT * FROM users
RIGHT JOIN dni
ON users.user_id = dni.user_id;

-- Gets all IDs along with their user's name (whether they have one or not)
SELECT name, dni_number FROM users
RIGHT JOIN dni
ON users.user_id = dni.user_id;

-- Gets the name of all users along with their ID (whether they have one or not)
SELECT name, dni_number FROM dni
RIGHT JOIN users
ON users.user_id = dni.user_id;

-- Gets the name of all languages along with their users (whether they have any or not)
SELECT users.name, languages.name
FROM users
RIGHT JOIN users_languages ON users.user_id=users_languages.user_id
RIGHT JOIN languages ON users_languages.language_id=languages.language_id;
```

> [!TIP]
> In an N:M relationship, the junction table always goes in the middle so you can use LEFT JOIN or RIGHT JOIN between the main tables.

### UNION
```sql
-- UNION removes duplicates

-- Gets all user ids from the dni and users tables (whether there is a relationship or not)
SELECT users.user_id AS u_user_id, dni.user_id AS d_user_id
FROM users
LEFT JOIN dni
ON users.user_id = dni.user_id
UNION
SELECT users.user_id AS user_id, dni.user_id AS d_user_id
FROM users
RIGHT JOIN dni
ON users.user_id = dni.user_id;

-- Gets all data from the dni and users tables (whether there is a relationship or not)
SELECT *
FROM users
LEFT JOIN dni
ON users.user_id = dni.user_id
UNION
SELECT *
FROM users
RIGHT JOIN dni
ON users.user_id = dni.user_id;

-- UNION ALL keeps duplicates
```

> [!TIP]
> UNION adds rows, NOT columns. The rows are stacked one below the other.

## INDEX
```sql
-- Creates an index named "idx_name" on the "users" table for the "name" field
CREATE INDEX idx_name ON users(name);

-- Creates a unique index named "idx_name" on the "users" table for the "name" field
CREATE UNIQUE INDEX idx_name ON users(name);

-- Creates an index named "idx_name_surname" on the "users" table for the "name" and "surname" fields
CREATE UNIQUE INDEX idx_name_surname ON users(name, surname);

-- Deletes the index named "idx_name"
DROP INDEX idx_name ON users;
```

> [!NOTE]
> Indexes let you find rows quickly without scanning the whole table, at the cost of using more space and making inserts and updates a bit slower.

## TRIGGERS
```sql
-- Creates a history table to use in the example
CREATE TABLE `hello_mysql`.`email_history` (
`email_history_id` INT NOT NULL AUTO_INCREMENT,
`user_id` INT NOT NULL,
`email` VARCHAR(100) NULL,
PRIMARY KEY (`email_history_id`),
UNIQUE INDEX `email_history_id_UNIQUE` (`email_history_id` ASC) VISIBLE);

-- Creates a trigger named "tg_email" that saves the previous email in the "email_history" table
-- whenever the "email" field is updated in the "users" table

-- DELIMITER is a directive that changes the SQL statement delimiter, which is ; by default.
-- It is used when defining a block of code, such as a procedure, that contains multiple
-- SQL statements ending with a semicolon inside the same block.
DELIMITER //
CREATE TRIGGER tg_email
AFTER UPDATE ON users
FOR EACH ROW
BEGIN
	IF OLD.email <> NEW.email THEN
		INSERT INTO email_history (user_id, email)
		VALUES (OLD.user_id, OLD.email);
	END IF;
END//
DELIMITER ;

-- Updates the "email" field of user 1 in the "users" table to test the trigger
UPDATE users SET email = 'eldukesitoxdxd@gmail.com' WHERE user_id = 1;

-- Deletes the trigger named "tg_email"
DROP TRIGGER tg_email;
```
> [!NOTE]
> A trigger runs automatically when an `INSERT`, `UPDATE` or `DELETE` happens on a table. `BEFORE` runs before the change, `AFTER` runs once it is done. Inside the trigger, `OLD` holds the previous values and `NEW` the new ones.

## VIEWS

```sql
-- Creates a view named "v_adult_users" with the name and age of users aged 18 or older
CREATE VIEW v_adult_users AS
SELECT name, age
FROM users
WHERE age >= 18;

-- Queries the view as if it were a table
SELECT * FROM v_adult_users;

-- Deletes the view named "v_adult_users"
DROP VIEW v_adult_users;
```

> [!NOTE]
> A view is a saved query that behaves like a virtual table. It stores no data of its own: every time you query it, it runs the underlying `SELECT` again.

## STORED PROCEDURES

```sql
-- Creates a stored procedure named "p_all_users" that returns all data from "users"
DELIMITER //
CREATE PROCEDURE p_all_users()
BEGIN
	SELECT * FROM users;
END//
DELIMITER ;

-- Calls the stored procedure "p_all_users"
CALL p_all_users();

-- Creates a stored procedure named "p_age_users" that receives an age as a parameter
DELIMITER //
CREATE PROCEDURE p_age_users(IN age_param int)
BEGIN
	SELECT * FROM users WHERE age = age_param;
END//
DELIMITER ;

-- Calls "p_age_users" with the value 30
CALL p_age_users(30);

-- Deletes the stored procedures
DROP PROCEDURE p_all_users;
DROP PROCEDURE p_age_users;
```

> [!TIP]
> Parameters can be `IN` (input), `OUT` (output) or `INOUT` (both). Stored procedures let you reuse logic and keep it inside the database.

## TRANSACTIONS

```sql
-- Starts a new transaction. From here on, every change is temporary
-- and only visible inside this transaction
START TRANSACTION;

UPDATE users SET age = 30 WHERE user_id = 1;
UPDATE users SET age = 25 WHERE user_id = 2;

-- Ends the transaction successfully: all changes become permanent and visible
COMMIT;
```

```sql
START TRANSACTION;

DELETE FROM users WHERE user_id = 3;

-- Undoes every change made in the transaction, returning the database
-- to the state it was in before the transaction started
ROLLBACK;
```

> [!NOTE]
> Transactions follow the **ACID** properties: **A**tomicity (all or nothing), **C**onsistency, **I**solation and **D**urability. A classic example is a bank transfer: the money must leave one account and arrive in the other, or neither change should happen.

## CONNECTORS (Python)

Applications connect to MySQL through a connector. With Python, the official one is `mysql-connector-python`:

```bash
pip install mysql-connector-python
```

```python
import mysql.connector


def print_user(user):
    # Connection settings (use your own values; never publish real credentials)
    config = {
        "host": "127.0.0.1",
        "port": "3306",
        "database": "hello_mysql",
        "user": "root",
        "password": "YOUR_PASSWORD"
    }

    connection = mysql.connector.connect(**config)
    cursor = connection.cursor()

    # Parameterized query: the value is sent separately from the SQL
    query = "SELECT * FROM users WHERE name = %s;"
    cursor.execute(query, (user,))
    result = cursor.fetchall()

    for row in result:
        print(row)

    cursor.close()
    connection.close()


print_user("Carlos")
```

### SQL Injection

If the query is built by concatenating user input, an attacker can inject their own SQL:

```python
# VULNERABLE: the input becomes part of the SQL statement
query = "SELECT * FROM users WHERE name = '" + user + "';"
cursor.execute(query)
```

With an input like this, the attacker closes the string and runs a second statement:

```python
print_user("'; UPDATE users SET age = '15' WHERE user_id = 1; -- ")
```

```python
# SAFE: parameterized query, the input is always treated as data
query = "SELECT * FROM users WHERE name = %s;"
cursor.execute(query, (user,))
```

> [!WARNING]
> Never build SQL queries by concatenating user input. Always use **parameterized queries** (also called prepared statements): the connector escapes the value, so the input can never change the structure of the query.