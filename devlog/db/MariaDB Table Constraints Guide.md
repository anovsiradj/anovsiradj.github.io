# MariaDB Table Constraints Guide

## Overview
Constraints in MariaDB enforce data integrity rules at the column or table level. They prevent invalid, duplicate, or orphaned data from being entered during `INSERT` or `UPDATE` operations.

---

## Core Constraint Types

| Constraint | Purpose | Key Behavior & Rules |
| :--- | :--- | :--- |
| **`PRIMARY KEY`** | Uniquely identifies each record in a table. | Combines `UNIQUE` and `NOT NULL`. Limited to one per table. |
| **`FOREIGN KEY`** | Links a column to a `PRIMARY KEY` or `UNIQUE` key in another table. | Enforces referential integrity. Supports `ON DELETE` and `ON UPDATE` actions (e.g., `CASCADE`, `RESTRICT`, `SET NULL`). |
| **`UNIQUE`** | Ensures all values in a column or group of columns are distinct. | Allows `NULL` values (multiple `NULL`s are permitted). Can be single-column or composite. |
| **`CHECK`** | Validates that column values satisfy a boolean expression. | Evaluated before `INSERT` or `UPDATE`. Cannot reference subqueries or `AUTO_INCREMENT` columns. |
| **`NOT NULL`** | Prevents a column from accepting `NULL` values. | Defined inline at the column level rather than as a table-level `CONSTRAINT` clause. |

---

## Syntax Variants

### 1. Inline Column-Level Constraints
Define rules directly after a column's data type during table creation.

```sql
CREATE TABLE users (
    id INT PRIMARY KEY,
    email VARCHAR(255) NOT NULL UNIQUE,
    age INT CHECK (age >= 18)
);
```

### 2. Named Table-Level Constraints
Use the `CONSTRAINT` keyword to assign an explicit name. Naming constraints makes troubleshooting, modifying, or dropping rules easier in production schemas.

```sql
CREATE TABLE orders (
    order_id INT,
    user_id INT,
    amount DECIMAL(10, 2),
    CONSTRAINT pk_orders PRIMARY KEY (order_id),
    CONSTRAINT fk_orders_user FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    CONSTRAINT chk_orders_amount CHECK (amount > 0)
);
```

### 3. Composite Constraints
Apply `PRIMARY KEY`, `UNIQUE`, or `FOREIGN KEY` across multiple columns to enforce rules on value combinations.

```sql
CREATE TABLE coordinates (
    latitude DECIMAL(9, 6),
    longitude DECIMAL(9, 6),
    CONSTRAINT uq_coordinates_lat_lon UNIQUE (latitude, longitude)
);
```

---

## Managing Existing Constraints

Use `ALTER TABLE` statements to add or remove constraints on existing tables.

### Adding Constraints
```sql
-- Add a UNIQUE constraint
ALTER TABLE users ADD CONSTRAINT uq_users_email UNIQUE (email);

-- Add a FOREIGN KEY constraint
ALTER TABLE orders ADD CONSTRAINT fk_orders_user FOREIGN KEY (user_id) REFERENCES users(id);

-- Add a CHECK constraint
ALTER TABLE orders ADD CONSTRAINT chk_orders_amount CHECK (amount > 0);
```

### Dropping Constraints
> **Note:** In MariaDB, `UNIQUE` constraints are backed by indexes and are dropped using `DROP INDEX`, whereas `FOREIGN KEY` and `CHECK` constraints use `DROP CONSTRAINT` (or `DROP FOREIGN KEY`).

```sql
-- Drop a PRIMARY KEY
ALTER TABLE users DROP PRIMARY KEY;

-- Drop a UNIQUE constraint
ALTER TABLE users DROP INDEX uq_users_email;

-- Drop a FOREIGN KEY constraint
ALTER TABLE orders DROP FOREIGN KEY fk_orders_user;

-- Drop a CHECK constraint
ALTER TABLE orders DROP CONSTRAINT chk_orders_amount;
```

---

## Best Practices
* **Always name your constraints:** Explicitly naming constraints (e.g., `fk_<table>_<column>`) avoids auto-generated identifiers and simplifies future migrations.
* **Index foreign keys:** MariaDB automatically creates an index on `FOREIGN KEY` columns if one does not exist, improving join and cascading delete performance.
* **Verify storage engine support:** `FOREIGN KEY` constraints require transactional storage engines such as **InnoDB**.

---

## References
* [MariaDB CONSTRAINT Documentation](https://mariadb.com)
