# Database Testing and Data Validation using SQL

A database testing project that validates a MySQL online-shop database for data integrity, constraints, relationships, and data quality using SQL queries.

## Overview

I built a small online-shop database (`qa_db`) and wrote SQL tests to check that:

- records are stored and updated correctly (insert and update validation)
- the database rejects bad data (NULL values, duplicates, CHECK and foreign key constraints)
- tables are linked correctly (JOIN-based relationship checks)
- numbers are consistent across related tables
- duplicate, missing, and invalid records in imported data can be detected

## Tools Used

- SQL
- MySQL 8
- MySQL Workbench
- Git and GitHub

## Database Structure

| Table | Purpose | Key rules |
|---|---|---|
| `users` | Customers | Primary key, `email` UNIQUE, `full_name` NOT NULL, `status` CHECK (ACTIVE / INACTIVE) |
| `products` | Items for sale | `price` CHECK (> 0), `stock` CHECK (>= 0) |
| `orders` | Customer orders | Foreign key to `users`, `status` CHECK (PLACED / SHIPPED / DELIVERED / CANCELLED) |
| `order_items` | Products in each order | Foreign keys to `orders` and `products`, `quantity` CHECK (> 0) |

Two staging tables, `stg_users` and `stg_orders`, hold deliberately dirty data that simulates records imported from an old system.

## Project Files

| File | What it does |
|---|---|
| `01_schema.sql` | Creates the database and four tables with constraints |
| `02_sample_data.sql` | Loads sample users, products, orders, and order items |
| `03_insert_update_tests.sql` | Tests insert, update, transaction commit, and rollback (DT01-DT07) |
| `04_constraint_tests.sql` | Tests that bad data is rejected: NULL, duplicate, CHECK, foreign key (DT08-DT18) |
| `05_join_and_consistency_tests.sql` | JOIN, aggregate, and consistency checks (DT19-DT28) |
| `06_dirty_data_checks.sql` | Creates dirty staging data and queries that find the problems (DQ01-DQ10) |
| `docs/DB_Test_Cases.xlsx` | Test case sheet with expected and actual results, plus a bug list |
| `docs/findings.md` | Summary of the problems found |

## How to Run

1. Install MySQL 8.0.16 or higher and MySQL Workbench.
2. Connect to your local MySQL server in Workbench.
3. Open and run the files in this order: `01`, `02`, `03`, `04`, `05`, `06`.
4. Run `01_schema.sql` and `02_sample_data.sql` again at any time to reset the database to a clean state.

Run `03` to `06` one statement at a time (`Ctrl + Enter`). The constraint tests in file `04` are meant to fail, and a rejected statement counts as a pass for that test.

## What Was Tested

**Insert and update validation (DT01-DT07)**
- Verified a new record after insert (row count, default values, generated id)
- Verified records after update, and that invalid updates are rejected
- Tested a multi-table order inside a transaction, and a ROLLBACK that restores the data

**NULL values and constraints (DT08-DT18)**
- NOT NULL, UNIQUE, CHECK, and foreign key violations
- Confirmed that row counts stayed the same after the rejected statements

**Relationships with JOINs (DT19-DT25)**
- INNER JOIN and LEFT JOIN across up to four tables
- Users without orders, orders without items, orphan order items
- Totals and counts per user and per product using GROUP BY, SUM, and COUNT

**Data consistency (DT26-DT28)**
- Order total equals the sum of its items
- Item price matches the product price
- No negative stock or non-positive prices

**Data quality on imported data (DQ01-DQ10)**
- Duplicate emails (ignoring upper/lower case) and duplicate order ids
- Missing names and emails, invalid email format, invalid phone numbers
- Orphan orders, negative or missing amounts, future-dated orders

## Test Results

| Item | Count |
|---|---|
| Total tests | 38 |
| Passed | [N] |
| Failed | [N] |
| Bugs logged | [N] |

Full results are in `docs/DB_Test_Cases.xlsx`, and the problems found are described in `docs/findings.md`.

## Key Findings

- The staging data contained 9 kinds of data quality problems, which the DQ queries detected (see `docs/findings.md`).
- The database constraints rejected every invalid insert and update in the constraint tests.
- A deliberate change to an order total was detected by the consistency query (DT26). It was created on purpose to prove the query works, and then corrected.

## Screenshots

Add your screenshots from the `docs` folder here, for example:

```markdown
![Tables created](docs/01_tables_created.png)
![JOIN result](docs/05_join_result.png)
![Summary of data quality problems](docs/06_summary.png)
```

## Skills Demonstrated

- Writing SQL queries to validate database records and application data
- Testing data integrity with primary keys, foreign keys, UNIQUE and CHECK constraints
- Finding duplicate, missing, and invalid records
- Using JOINs and aggregate queries (COUNT, SUM, GROUP BY, HAVING) to verify results
- Documenting test cases, results, and defects

## Author

[Your Name] | [LinkedIn URL] | [Email]
