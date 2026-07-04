# PostgreSQL Guide: ACID Properties & Queries in Detail

---

# PART 1: ACID PROPERTIES

ACID is the set of guarantees a relational database makes about how transactions behave, ensuring data stays correct even under concurrent access, crashes, or errors. PostgreSQL implements ACID fully.

## What is a Transaction?

A transaction is a sequence of one or more SQL operations executed as a single logical unit of work — either all of them succeed and are saved (committed), or none of them are (rolled back).

```sql
BEGIN;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
UPDATE accounts SET balance = balance + 100 WHERE id = 2;
COMMIT;
```
If anything fails between `BEGIN` and `COMMIT`, you can run `ROLLBACK` instead, and neither update takes effect — the classic "transfer money between two accounts" example, where you never want money to leave one account without arriving in the other.

---

## A — Atomicity

**Definition**: All operations in a transaction succeed together, or none of them do. There's no partial completion.

**Why it matters**: In the transfer example above, if the debit succeeds but the credit fails (e.g., the server crashes mid-transaction), atomicity guarantees PostgreSQL rolls back the debit too — money isn't lost.

**How PostgreSQL implements it**: via the Write-Ahead Log (WAL) — changes are first written to a durable log before being applied, so on crash recovery, Postgres can replay or discard incomplete transactions to restore atomicity.

**Example — explicit rollback:**
```sql
BEGIN;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
-- Something goes wrong here (e.g., application detects insufficient funds downstream)
ROLLBACK; -- undoes the UPDATE completely, as if it never happened
```

**Savepoints** — partial rollback within a transaction:
```sql
BEGIN;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
SAVEPOINT sp1;
UPDATE accounts SET balance = balance + 100 WHERE id = 2;
ROLLBACK TO sp1; -- undoes only the second update, keeps the first
COMMIT;
```

---

## C — Consistency

**Definition**: A transaction can only bring the database from one valid state to another valid state — all defined rules (constraints, triggers, cascades) must hold before and after.

**How PostgreSQL enforces it**:
- **Constraints**: `PRIMARY KEY`, `FOREIGN KEY`, `UNIQUE`, `CHECK`, `NOT NULL` — if a transaction would violate any of these, PostgreSQL rejects it (rolls back), preventing invalid data from ever being committed.
- **Triggers**: custom logic that runs automatically on INSERT/UPDATE/DELETE, can enforce business rules beyond simple constraints.

**Example:**
```sql
CREATE TABLE accounts (
  id SERIAL PRIMARY KEY,
  balance NUMERIC CHECK (balance >= 0) -- consistency rule: balance can never go negative
);

BEGIN;
UPDATE accounts SET balance = balance - 1000 WHERE id = 1; -- would make balance negative
COMMIT; -- PostgreSQL raises an error and the transaction is aborted; the CHECK constraint failed
```
Consistency here is a joint responsibility: the database enforces its declared constraints, but the application must also design correct transaction logic (consistency isn't magic — it's the "rules" being upheld, not a guarantee your business logic itself is correct).

---

## I — Isolation

**Definition**: Concurrent transactions shouldn't interfere with each other — each transaction should behave as if it were the only one running, even though many may execute at the same time for performance.

**Isolation levels in PostgreSQL** (from `SET TRANSACTION ISOLATION LEVEL ...`):

| Level | Dirty Read | Non-Repeatable Read | Phantom Read | Notes |
|---|---|---|---|---|
| Read Uncommitted | Not possible* | Possible | Possible | *PostgreSQL treats this the same as Read Committed — it doesn't implement true dirty reads |
| Read Committed (default) | No | Possible | Possible | Each statement sees only data committed before it started |
| Repeatable Read | No | No | Possible* | *PostgreSQL's implementation also prevents phantom reads in practice via snapshot isolation |
| Serializable | No | No | No | Strictest — behaves as if transactions ran one at a time, sequentially |

**Common concurrency anomalies:**
- **Dirty read**: reading uncommitted changes from another transaction (which might get rolled back) — PostgreSQL never allows this at any isolation level.
- **Non-repeatable read**: reading the same row twice in a transaction and getting different values because another transaction committed a change in between.
- **Phantom read**: re-running the same query twice in a transaction and getting a different *set of rows* (e.g., a new row was inserted by another transaction that now matches your WHERE clause).

**Example — Read Committed (PostgreSQL's default):**
```sql
-- Transaction A
BEGIN;
SELECT balance FROM accounts WHERE id = 1; -- sees 500

-- Meanwhile, Transaction B commits an update to balance = 300

SELECT balance FROM accounts WHERE id = 1; -- Transaction A now sees 300 (non-repeatable read)
COMMIT;
```

**Example — Serializable (strictest, prevents all anomalies):**
```sql
BEGIN ISOLATION LEVEL SERIALIZABLE;
-- ... queries ...
COMMIT;
```
If PostgreSQL detects that running this transaction concurrently with others could produce a result different from some serial (one-at-a-time) execution, it aborts the transaction with a serialization error, and the application is expected to retry it.

**Trade-off**: stricter isolation = stronger correctness guarantees but more aborted/retried transactions and lower concurrency/throughput. Choosing an isolation level is a deliberate trade-off between correctness and performance for your specific workload.

---

## D — Durability

**Definition**: Once a transaction is committed, it stays committed — even if the database crashes immediately afterward, a power failure occurs, or the OS restarts.

**How PostgreSQL implements it**: the **Write-Ahead Log (WAL)**. Before any data change is applied to the actual database files (which happens periodically/lazily for performance), the change is first written to the WAL and flushed to durable disk storage. On `COMMIT`, PostgreSQL doesn't return success to the client until the relevant WAL records are safely on disk. If the server crashes right after, WAL replay during startup recovery reconstructs the committed changes.

**Related settings:**
- `synchronous_commit`: controls how strictly Postgres waits for WAL to be flushed before confirming a commit — `on` (default, safest), `off` (faster but risks losing the last few commits on crash), or intermediate options for replication scenarios.
- `fsync`: whether Postgres forces the OS to physically flush WAL writes to disk (should always be `on` in production — disabling it trades durability for speed and is considered dangerous).

**Example — why durability matters:**
```sql
BEGIN;
INSERT INTO orders (customer_id, total) VALUES (42, 199.99);
COMMIT; -- once this returns success, the order is guaranteed durable
-- Even if the server crashes 1 millisecond later, the order row will be there after restart
```

---

## ACID Summary Table

| Property | Guarantees | PostgreSQL Mechanism |
|---|---|---|
| Atomicity | All-or-nothing | Write-Ahead Log, rollback segments, savepoints |
| Consistency | Valid state transitions | Constraints (PK/FK/UNIQUE/CHECK), triggers |
| Isolation | Concurrent transactions don't corrupt each other | MVCC (Multi-Version Concurrency Control), isolation levels |
| Durability | Committed data survives crashes | Write-Ahead Log, fsync |

## MVCC — How PostgreSQL Actually Implements Isolation

PostgreSQL uses **Multi-Version Concurrency Control** instead of locking rows for every read. When a row is updated, Postgres doesn't overwrite it in place — it writes a new version of the row and keeps the old version around (marked with visibility metadata: `xmin`/`xmax` transaction IDs) until no transaction needs it anymore. Each transaction sees a consistent "snapshot" of the database as of when it started (for Repeatable Read/Serializable) or as of each statement (for Read Committed), rather than being blocked by concurrent writers. This is why readers don't block writers and writers don't block readers in PostgreSQL — a key practical advantage over lock-based-only concurrency models. Old row versions that are no longer visible to any transaction are eventually cleaned up by **VACUUM**.

---

# PART 2: QUERIES IN DETAIL

## Sample Schema Used Throughout

```sql
CREATE TABLE customers (
  id SERIAL PRIMARY KEY,
  name VARCHAR(100) NOT NULL,
  email VARCHAR(150) UNIQUE NOT NULL,
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE orders (
  id SERIAL PRIMARY KEY,
  customer_id INTEGER REFERENCES customers(id),
  total NUMERIC(10,2) NOT NULL,
  status VARCHAR(20) DEFAULT 'pending',
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE order_items (
  id SERIAL PRIMARY KEY,
  order_id INTEGER REFERENCES orders(id),
  product_name VARCHAR(100),
  quantity INTEGER,
  price NUMERIC(10,2)
);
```

---

## 1. Basic SELECT Queries

```sql
SELECT * FROM customers;
SELECT name, email FROM customers;
SELECT name FROM customers WHERE created_at > '2026-01-01';
SELECT DISTINCT status FROM orders; -- unique values only
SELECT name FROM customers ORDER BY created_at DESC LIMIT 10;
SELECT name FROM customers ORDER BY created_at DESC LIMIT 10 OFFSET 20; -- pagination
```
- `WHERE` filters rows before grouping/aggregation.
- `ORDER BY ... DESC/ASC` sorts results.
- `LIMIT`/`OFFSET` implement pagination — note `OFFSET` gets slower on large tables since Postgres still has to scan/skip the offset rows; keyset pagination (`WHERE id > last_seen_id LIMIT 10`) scales better for deep pagination.

---

## 2. Filtering: WHERE, comparison & logical operators

```sql
SELECT * FROM orders WHERE total > 100 AND status = 'pending';
SELECT * FROM orders WHERE status IN ('pending', 'processing');
SELECT * FROM orders WHERE total BETWEEN 50 AND 200;
SELECT * FROM customers WHERE email LIKE '%@gmail.com'; -- pattern match
SELECT * FROM customers WHERE email ILIKE '%GMAIL%'; -- case-insensitive
SELECT * FROM orders WHERE customer_id IS NULL; -- NULL checks need IS NULL, not = NULL
SELECT * FROM orders WHERE NOT status = 'cancelled';
```
`= NULL` never matches anything (NULL means "unknown," and comparisons with unknown are always unknown) — `IS NULL`/`IS NOT NULL` are required.

---

## 3. Aggregate Functions & GROUP BY

```sql
SELECT COUNT(*) FROM orders;
SELECT status, COUNT(*) AS order_count FROM orders GROUP BY status;
SELECT customer_id, SUM(total) AS total_spent FROM orders GROUP BY customer_id;
SELECT customer_id, AVG(total), MIN(total), MAX(total) FROM orders GROUP BY customer_id;

-- HAVING filters AFTER grouping (WHERE filters BEFORE grouping)
SELECT customer_id, SUM(total) AS total_spent
FROM orders
GROUP BY customer_id
HAVING SUM(total) > 500;
```
Key rule: any column in `SELECT` that isn't inside an aggregate function must appear in `GROUP BY`.

---

## 4. JOINs (the most-asked query topic)

```sql
-- INNER JOIN: only rows with matches in both tables
SELECT c.name, o.total
FROM customers c
INNER JOIN orders o ON c.id = o.customer_id;

-- LEFT JOIN: all rows from customers, matching orders if they exist (NULL otherwise)
SELECT c.name, o.total
FROM customers c
LEFT JOIN orders o ON c.id = o.customer_id;

-- RIGHT JOIN: all rows from orders, matching customers if they exist
SELECT c.name, o.total
FROM customers c
RIGHT JOIN orders o ON c.id = o.customer_id;

-- FULL OUTER JOIN: all rows from both sides, matched where possible
SELECT c.name, o.total
FROM customers c
FULL OUTER JOIN orders o ON c.id = o.customer_id;

-- Find customers with NO orders (classic anti-join pattern)
SELECT c.name
FROM customers c
LEFT JOIN orders o ON c.id = o.customer_id
WHERE o.id IS NULL;

-- Self join example (e.g., employees table with a manager_id referencing the same table)
SELECT e.name AS employee, m.name AS manager
FROM employees e
LEFT JOIN employees m ON e.manager_id = m.id;
```

**Visualizing JOINs**: think of INNER JOIN as the intersection of two sets, LEFT JOIN as "everything on the left plus overlap," FULL OUTER JOIN as the union of both sets.

---

## 5. Subqueries

```sql
-- Subquery in WHERE
SELECT name FROM customers
WHERE id IN (SELECT customer_id FROM orders WHERE total > 1000);

-- Correlated subquery (references the outer query, runs once per outer row)
SELECT c.name
FROM customers c
WHERE EXISTS (
  SELECT 1 FROM orders o WHERE o.customer_id = c.id AND o.total > 1000
);

-- Subquery in FROM (derived table)
SELECT status, avg_total
FROM (
  SELECT status, AVG(total) AS avg_total FROM orders GROUP BY status
) AS status_avgs
WHERE avg_total > 100;

-- Scalar subquery in SELECT
SELECT name,
  (SELECT COUNT(*) FROM orders o WHERE o.customer_id = c.id) AS order_count
FROM customers c;
```
`EXISTS` is often more efficient than `IN` for correlated checks against large tables, since it can short-circuit on the first match rather than materializing a full list.

---

## 6. Common Table Expressions (CTEs) — `WITH`

```sql
WITH high_value_orders AS (
  SELECT customer_id, total FROM orders WHERE total > 1000
)
SELECT c.name, h.total
FROM customers c
JOIN high_value_orders h ON c.id = h.customer_id;

-- Multiple CTEs
WITH customer_totals AS (
  SELECT customer_id, SUM(total) AS total_spent FROM orders GROUP BY customer_id
),
top_customers AS (
  SELECT * FROM customer_totals WHERE total_spent > 5000
)
SELECT c.name, t.total_spent
FROM customers c
JOIN top_customers t ON c.id = t.customer_id;

-- Recursive CTE (e.g., traversing a category tree)
WITH RECURSIVE category_tree AS (
  SELECT id, name, parent_id FROM categories WHERE parent_id IS NULL -- base case (roots)
  UNION ALL
  SELECT c.id, c.name, c.parent_id
  FROM categories c
  JOIN category_tree ct ON c.parent_id = ct.id -- recursive case
)
SELECT * FROM category_tree;
```
CTEs improve readability by breaking complex queries into named, logical steps — think of them as temporary named result sets scoped to a single query. Recursive CTEs are the standard way to query hierarchical/tree-structured data in SQL.

---

## 7. Window Functions

Window functions perform calculations across a set of rows related to the current row, without collapsing rows the way `GROUP BY` does — each input row still appears in the output.

```sql
-- Running total of order amounts per customer, ordered by date
SELECT
  customer_id, total, created_at,
  SUM(total) OVER (PARTITION BY customer_id ORDER BY created_at) AS running_total
FROM orders;

-- Rank customers by total spend
SELECT
  customer_id,
  SUM(total) AS total_spent,
  RANK() OVER (ORDER BY SUM(total) DESC) AS spend_rank
FROM orders
GROUP BY customer_id;

-- ROW_NUMBER for deduplication (e.g., keep only the latest order per customer)
SELECT * FROM (
  SELECT *, ROW_NUMBER() OVER (PARTITION BY customer_id ORDER BY created_at DESC) AS rn
  FROM orders
) sub
WHERE rn = 1;

-- LAG/LEAD: compare a row to the previous/next row
SELECT
  customer_id, total, created_at,
  LAG(total) OVER (PARTITION BY customer_id ORDER BY created_at) AS previous_order_total
FROM orders;
```
`RANK()` leaves gaps after ties (1,2,2,4); `DENSE_RANK()` doesn't (1,2,2,3); `ROW_NUMBER()` always assigns a unique sequential number regardless of ties.

---

## 8. INSERT, UPDATE, DELETE

```sql
INSERT INTO customers (name, email) VALUES ('Alice', 'alice@example.com');

-- Insert multiple rows
INSERT INTO customers (name, email) VALUES
  ('Bob', 'bob@example.com'),
  ('Carol', 'carol@example.com');

-- Insert with conflict handling (upsert)
INSERT INTO customers (email, name) VALUES ('alice@example.com', 'Alice Updated')
ON CONFLICT (email) DO UPDATE SET name = EXCLUDED.name;

UPDATE orders SET status = 'shipped' WHERE id = 5;
UPDATE orders SET total = total * 1.1 WHERE status = 'pending'; -- 10% increase

DELETE FROM orders WHERE status = 'cancelled' AND created_at < NOW() - INTERVAL '1 year';

-- RETURNING clause: get back the affected rows without a separate SELECT
INSERT INTO customers (name, email) VALUES ('Dave', 'dave@example.com') RETURNING id;
UPDATE orders SET status = 'shipped' WHERE id = 5 RETURNING *;
```

---

## 9. Indexes & Query Performance

```sql
CREATE INDEX idx_orders_customer_id ON orders(customer_id);
CREATE UNIQUE INDEX idx_customers_email ON customers(email);
CREATE INDEX idx_orders_status_created ON orders(status, created_at); -- composite index

-- Analyze how a query executes
EXPLAIN SELECT * FROM orders WHERE customer_id = 5;
EXPLAIN ANALYZE SELECT * FROM orders WHERE customer_id = 5; -- also runs it and shows real timing
```
- An index lets Postgres jump directly to matching rows (typically via a B-tree) instead of scanning the entire table (a "sequential scan").
- Composite indexes are most useful when queries filter on a matching left-to-right prefix of the indexed columns (an index on `(status, created_at)` helps a query filtering on `status` alone, or on `status AND created_at`, but not on `created_at` alone).
- `EXPLAIN ANALYZE` output shows whether Postgres used an index scan or a sequential scan, and the actual cost/time — the primary tool for diagnosing slow queries.
- Indexes speed up reads but add overhead to writes (every INSERT/UPDATE/DELETE must also update the index), so they're a trade-off, not a free win — don't index every column blindly.

---

## 10. Transactions & Locking in Practice

```sql
BEGIN;
SELECT * FROM accounts WHERE id = 1 FOR UPDATE; -- row-level lock, blocks other transactions from modifying this row until commit/rollback
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
COMMIT;
```
`SELECT ... FOR UPDATE` is used to explicitly lock rows you're about to modify, preventing race conditions in read-modify-write patterns (e.g., checking a balance is sufficient before deducting from it) — critical in concurrent environments where MVCC alone doesn't prevent lost updates on read-then-write logic.

---

## 11. Useful String, Date & JSON Functions

```sql
-- String functions
SELECT UPPER(name), LOWER(email), LENGTH(name) FROM customers;
SELECT CONCAT(name, ' <', email, '>') FROM customers;

-- Date functions
SELECT NOW(), CURRENT_DATE;
SELECT * FROM orders WHERE created_at >= NOW() - INTERVAL '7 days';
SELECT DATE_TRUNC('month', created_at) AS month, COUNT(*) FROM orders GROUP BY month;

-- JSON/JSONB columns (Postgres supports storing/querying JSON natively)
SELECT data->>'name' AS name FROM events WHERE data->>'type' = 'signup';
SELECT * FROM events WHERE data @> '{"type": "signup"}'; -- JSONB containment operator
```
`JSONB` (binary JSON) is generally preferred over plain `JSON` for querying, since it's stored in a parsed, indexable binary format rather than as raw text.

---

## Quick Reference: Query Execution Order (Logical, Not Written Order)

SQL is written as `SELECT ... FROM ... WHERE ... GROUP BY ... HAVING ... ORDER BY ... LIMIT`, but it's logically *processed* in this order:

1. `FROM` (and `JOIN`s) — determine the working set of rows
2. `WHERE` — filter individual rows
3. `GROUP BY` — group rows
4. `HAVING` — filter groups
5. `SELECT` — compute output columns (including aggregates)
6. `ORDER BY` — sort the result
7. `LIMIT`/`OFFSET` — restrict the number of rows returned

This is why you can't reference a `SELECT` column alias in `WHERE` (it doesn't exist yet at that stage) but you generally can in `ORDER BY` (it's computed by then) — a frequent interview gotcha.

---

## How to Use This Guide
- **ACID (Part 1)** is a near-guaranteed interview topic for any backend/database role — be ready to explain each property with a concrete example and name the PostgreSQL mechanism behind it (WAL, MVCC, constraints).
- **Queries (Part 2)** move from basic SELECTs to the topics that separate junior from senior candidates: JOINs (especially anti-joins and self-joins), window functions, CTEs (especially recursive ones), and indexing/EXPLAIN ANALYZE for performance reasoning.
- A very common combined question: "Explain how PostgreSQL's MVCC relates to isolation levels" — this bridges both parts of this guide.
