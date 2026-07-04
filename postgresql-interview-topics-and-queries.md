# PostgreSQL Interview Guide: Topics & Queries in Detail

---

# PART 1: CORE CONCEPTS

## 1. What is PostgreSQL?

PostgreSQL is an open-source, object-relational database management system (ORDBMS) known for standards compliance, extensibility (custom types, functions, operators), and robustness. Unlike MySQL (traditionally more focused on speed/simplicity), Postgres emphasizes correctness, advanced SQL feature support (window functions, CTEs, full JSON support), and extensibility (you can add custom data types, index types like GiST/GIN, and even procedural languages).

**Postgres vs MySQL vs NoSQL (quick framing for interviews)**
- Postgres vs MySQL: Postgres has richer feature support (arrays, JSONB, full-text search, window functions historically earlier/more complete, better support for complex queries and constraints); MySQL historically had simpler replication setup and was slightly faster for simple read-heavy workloads, though this gap has narrowed significantly.
- SQL vs NoSQL: relational DBs like Postgres enforce a fixed schema and strong consistency/relationships (foreign keys, joins); NoSQL databases (MongoDB, etc.) favor flexible schemas and horizontal scalability, often trading off some consistency guarantees. Postgres itself also supports flexible JSONB columns, blurring this line for many use cases.

---

## 2. Database Design & Normalization

**Normalization** is the process of organizing tables to reduce data redundancy and prevent update/insert/delete anomalies.

- **1NF (First Normal Form)**: each column holds atomic (indivisible) values, no repeating groups. (A column storing `"apple,banana,orange"` as one string violates 1NF — should be a separate table.)
- **2NF**: must be in 1NF, and every non-key column must depend on the *entire* primary key (relevant for composite keys) — no partial dependency.
- **3NF**: must be in 2NF, and no non-key column depends on another non-key column (no transitive dependency). E.g., storing both `customer_id` and `customer_city` in an `orders` table is a 3NF violation if `customer_city` really depends on `customer_id`, not on the order itself — it belongs in the `customers` table.

**Example of normalizing a denormalized table:**
```sql
-- Denormalized (repeats customer info on every order, risk of inconsistency)
CREATE TABLE orders_bad (
  id SERIAL PRIMARY KEY,
  customer_name VARCHAR(100),
  customer_email VARCHAR(100),
  total NUMERIC
);

-- Normalized
CREATE TABLE customers (
  id SERIAL PRIMARY KEY,
  name VARCHAR(100),
  email VARCHAR(100) UNIQUE
);
CREATE TABLE orders (
  id SERIAL PRIMARY KEY,
  customer_id INTEGER REFERENCES customers(id),
  total NUMERIC
);
```

**When to denormalize**: for read-heavy reporting/analytics workloads, deliberately duplicating data (or using materialized views) can avoid expensive joins — a common trade-off interviewers like to probe ("when would you break normalization rules on purpose?").

---

## 3. Keys & Constraints

```sql
CREATE TABLE orders (
  id SERIAL PRIMARY KEY,                          -- unique row identifier
  customer_id INTEGER NOT NULL REFERENCES customers(id) ON DELETE CASCADE,
  order_number VARCHAR(20) UNIQUE NOT NULL,        -- unique constraint
  total NUMERIC(10,2) CHECK (total >= 0),          -- check constraint
  status VARCHAR(20) DEFAULT 'pending'             -- default value
);
```
- **Primary key**: uniquely identifies each row; implicitly `NOT NULL` + `UNIQUE`; a table can have only one.
- **Foreign key**: enforces referential integrity — a value in one table must match an existing value in another (or be NULL, if allowed). `ON DELETE CASCADE` automatically deletes dependent rows; `ON DELETE SET NULL` nulls the reference instead; `ON DELETE RESTRICT` (default-ish behavior) blocks the delete if dependents exist.
- **Unique constraint**: no two rows can share the same value in that column (or column combination).
- **Check constraint**: enforces a custom boolean condition on column values.
- **Composite key**: a primary/unique key spanning multiple columns, e.g., `PRIMARY KEY (order_id, product_id)` for a join table.

---

## 4. Data Types Worth Knowing

- Numeric: `INTEGER`, `BIGINT`, `NUMERIC(precision, scale)` (exact, good for money), `REAL`/`DOUBLE PRECISION` (floating point, avoid for money due to rounding errors).
- Text: `VARCHAR(n)`, `TEXT` (no length limit, and in Postgres there's negligible performance difference vs VARCHAR, unlike some other databases).
- Date/time: `DATE`, `TIME`, `TIMESTAMP`, `TIMESTAMPTZ` (timestamp with time zone — generally recommended for anything user-facing/global to avoid ambiguity).
- `BOOLEAN`
- `JSON` / `JSONB` — JSONB stores data in a decomposed binary format enabling indexing and faster querying; plain JSON stores exact text (preserves whitespace/key order) but is slower to query.
- `ARRAY` — Postgres allows columns to store arrays natively, e.g. `tags TEXT[]`.
- `UUID` — often used as a primary key alternative to serial integers, especially in distributed systems, to avoid collisions across services without central coordination.
- `ENUM` — a custom type restricting a column to a fixed set of values (`CREATE TYPE status AS ENUM ('pending','shipped','cancelled')`).

---

## 5. Indexing Strategies (Deeper Dive)

- **B-tree** (default): good for equality and range queries (`=`, `<`, `>`, `BETWEEN`), and sorting.
- **Hash**: good only for equality checks, rarely used explicitly since B-tree covers equality well too.
- **GIN** (Generalized Inverted Index): good for indexing composite/array values, full-text search, and JSONB containment queries (`@>`).
- **GiST**: used for geometric data types and full-text search variants; supports "nearest neighbor" type queries.
- **Partial index**: indexes only a subset of rows matching a condition, saving space and improving performance for queries that always filter on that condition:
```sql
CREATE INDEX idx_active_orders ON orders(customer_id) WHERE status = 'active';
```
- **Covering index** (via `INCLUDE`): adds extra non-key columns to an index so a query can be satisfied entirely from the index without touching the table (an "index-only scan"):
```sql
CREATE INDEX idx_orders_covering ON orders(customer_id) INCLUDE (total, status);
```

**When NOT to index**: on small tables (a sequential scan is often faster than an index lookup for a table with a few hundred rows), on columns rarely used in `WHERE`/`JOIN`/`ORDER BY`, or on columns with very low cardinality (e.g., a boolean column) where the index doesn't narrow things down much — unless it's a partial index targeting the rare value.

---

## 6. Views & Materialized Views

```sql
-- Regular view: a saved query, re-executed every time it's queried
CREATE VIEW customer_order_totals AS
SELECT c.id, c.name, COALESCE(SUM(o.total), 0) AS total_spent
FROM customers c
LEFT JOIN orders o ON c.id = o.customer_id
GROUP BY c.id, c.name;

SELECT * FROM customer_order_totals WHERE total_spent > 1000;

-- Materialized view: query result is physically stored, must be refreshed manually
CREATE MATERIALIZED VIEW customer_order_totals_mv AS
SELECT c.id, c.name, SUM(o.total) AS total_spent
FROM customers c
JOIN orders o ON c.id = o.customer_id
GROUP BY c.id, c.name;

REFRESH MATERIALIZED VIEW customer_order_totals_mv;
```
Regular views add no storage cost but re-run the underlying query every time (no free performance win); materialized views cache the result physically for fast reads but can go stale until explicitly refreshed — a classic consistency-vs-performance trade-off, well-suited for dashboards/reports that don't need up-to-the-second data.

---

## 7. Stored Procedures & Functions

```sql
CREATE OR REPLACE FUNCTION get_customer_total(cust_id INTEGER)
RETURNS NUMERIC AS $$
DECLARE
  total_amount NUMERIC;
BEGIN
  SELECT COALESCE(SUM(total), 0) INTO total_amount
  FROM orders WHERE customer_id = cust_id;
  RETURN total_amount;
END;
$$ LANGUAGE plpgsql;

SELECT get_customer_total(5);
```
Functions (`FUNCTION`) return a value and can be used inside queries; procedures (`PROCEDURE`, via `CALL`) are for operations that don't need to return a value and can manage their own transactions internally. `plpgsql` is Postgres's built-in procedural language, adding loops, conditionals, and variables on top of SQL.

**Triggers** — run functions automatically on data changes:
```sql
CREATE OR REPLACE FUNCTION update_timestamp() RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = NOW();
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER set_updated_at
BEFORE UPDATE ON orders
FOR EACH ROW
EXECUTE FUNCTION update_timestamp();
```

---

## 8. Replication & High Availability (Conceptual)

- **Streaming replication**: a primary server continuously ships WAL records to one or more replicas, which replay them to stay in sync — used for read scaling (route reads to replicas) and failover (promote a replica if the primary fails).
- **Synchronous vs asynchronous replication**: synchronous waits for a replica to confirm receipt before committing on the primary (safer, but adds latency and reduces availability if the replica is down); asynchronous doesn't wait (faster, but risks losing the most recent transactions if the primary fails before replicas catch up).
- **Logical replication**: replicates specific tables/changes at the row level (rather than the whole binary WAL stream), enabling more flexible use cases like replicating between different Postgres versions or selectively replicating a subset of tables.

## 9. Backup & Recovery (Conceptual)

- `pg_dump`: logical backup of a database (or specific tables) as SQL/custom format — flexible, portable across versions, but slower to restore for very large databases.
- `pg_basebackup` / continuous WAL archiving: physical backup of the whole data directory, enabling point-in-time recovery (PITR) by replaying WAL up to a specific moment (crucial for recovering from accidental data loss, e.g., "restore to just before that bad DELETE ran").

## 10. VACUUM & Autovacuum

Because of MVCC, updated/deleted rows leave behind old "dead" row versions that must eventually be cleaned up. `VACUUM` reclaims that space; `VACUUM ANALYZE` also updates planner statistics so the query planner makes good decisions. `autovacuum` runs this automatically in the background based on configurable thresholds — a table under heavy write/update load with autovacuum disabled or misconfigured is a classic real-world cause of "the database got slower and slower over time" incidents (table/index bloat).

---

# PART 2: QUERIES IN DETAIL (WITH PRACTICE PROBLEMS)

## Sample Schema Used Throughout

```sql
CREATE TABLE customers (
  id SERIAL PRIMARY KEY,
  name VARCHAR(100) NOT NULL,
  email VARCHAR(150) UNIQUE NOT NULL,
  city VARCHAR(50),
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE orders (
  id SERIAL PRIMARY KEY,
  customer_id INTEGER REFERENCES customers(id),
  total NUMERIC(10,2) NOT NULL,
  status VARCHAR(20) DEFAULT 'pending',
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE products (
  id SERIAL PRIMARY KEY,
  name VARCHAR(100),
  price NUMERIC(10,2),
  category VARCHAR(50)
);

CREATE TABLE order_items (
  id SERIAL PRIMARY KEY,
  order_id INTEGER REFERENCES orders(id),
  product_id INTEGER REFERENCES products(id),
  quantity INTEGER,
  price NUMERIC(10,2)
);
```

---

## 1. Filtering & Sorting

```sql
SELECT * FROM customers WHERE city = 'Delhi' ORDER BY created_at DESC;
SELECT * FROM orders WHERE total BETWEEN 100 AND 500;
SELECT * FROM customers WHERE city IN ('Delhi', 'Mumbai', 'Bangalore');
SELECT * FROM customers WHERE name ILIKE '%raj%'; -- case-insensitive partial match
SELECT * FROM orders WHERE created_at >= NOW() - INTERVAL '30 days';
```

## 2. Aggregations & Grouping

```sql
-- Total revenue per month
SELECT DATE_TRUNC('month', created_at) AS month, SUM(total) AS revenue
FROM orders
GROUP BY month
ORDER BY month;

-- Customers with more than 5 orders
SELECT customer_id, COUNT(*) AS order_count
FROM orders
GROUP BY customer_id
HAVING COUNT(*) > 5;

-- Average order value by status
SELECT status, ROUND(AVG(total), 2) AS avg_order_value
FROM orders
GROUP BY status;
```

## 3. Multi-table JOINs

```sql
-- Full order details: customer name + product breakdown
SELECT c.name AS customer, p.name AS product, oi.quantity, oi.price
FROM orders o
JOIN customers c ON o.customer_id = c.id
JOIN order_items oi ON oi.order_id = o.id
JOIN products p ON p.id = oi.product_id;

-- Revenue per product category
SELECT p.category, SUM(oi.quantity * oi.price) AS revenue
FROM order_items oi
JOIN products p ON p.id = oi.product_id
GROUP BY p.category
ORDER BY revenue DESC;

-- Customers who never placed an order (anti-join)
SELECT c.name
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.id
WHERE o.id IS NULL;
```

## 4. Subqueries & CTEs

```sql
-- Customers who spent more than the average customer
WITH customer_totals AS (
  SELECT customer_id, SUM(total) AS total_spent
  FROM orders
  GROUP BY customer_id
)
SELECT c.name, ct.total_spent
FROM customers c
JOIN customer_totals ct ON ct.customer_id = c.id
WHERE ct.total_spent > (SELECT AVG(total_spent) FROM customer_totals);

-- Top-selling product per category using window functions inside a CTE
WITH product_sales AS (
  SELECT
    p.category, p.name,
    SUM(oi.quantity) AS units_sold,
    RANK() OVER (PARTITION BY p.category ORDER BY SUM(oi.quantity) DESC) AS rnk
  FROM order_items oi
  JOIN products p ON p.id = oi.product_id
  GROUP BY p.category, p.name
)
SELECT category, name, units_sold
FROM product_sales
WHERE rnk = 1;
```

## 5. Window Functions (Practical Scenarios)

```sql
-- Rank orders by value within each customer
SELECT customer_id, id, total,
  RANK() OVER (PARTITION BY customer_id ORDER BY total DESC) AS order_rank
FROM orders;

-- Running monthly revenue total (cumulative)
SELECT
  DATE_TRUNC('month', created_at) AS month,
  SUM(total) AS monthly_revenue,
  SUM(SUM(total)) OVER (ORDER BY DATE_TRUNC('month', created_at)) AS cumulative_revenue
FROM orders
GROUP BY month
ORDER BY month;

-- Percentage of total revenue contributed by each customer
SELECT
  customer_id,
  SUM(total) AS spent,
  ROUND(100.0 * SUM(total) / SUM(SUM(total)) OVER (), 2) AS pct_of_total
FROM orders
GROUP BY customer_id;
```

## 6. Set Operations

```sql
-- UNION removes duplicates; UNION ALL keeps them (faster, no dedup step)
SELECT email FROM customers WHERE city = 'Delhi'
UNION
SELECT email FROM customers WHERE created_at > NOW() - INTERVAL '30 days';

-- INTERSECT: rows present in both queries
SELECT customer_id FROM orders WHERE status = 'pending'
INTERSECT
SELECT customer_id FROM orders WHERE total > 500;

-- EXCEPT: rows in the first query but not the second
SELECT id FROM customers
EXCEPT
SELECT customer_id FROM orders;
```

## 7. Conditional Logic in Queries

```sql
SELECT
  id, total,
  CASE
    WHEN total > 1000 THEN 'high'
    WHEN total > 100 THEN 'medium'
    ELSE 'low'
  END AS order_tier
FROM orders;

-- Conditional aggregation (pivot-like pattern)
SELECT
  customer_id,
  COUNT(*) FILTER (WHERE status = 'completed') AS completed_orders,
  COUNT(*) FILTER (WHERE status = 'cancelled') AS cancelled_orders
FROM orders
GROUP BY customer_id;
```

## 8. Practice Problems (Common in Interviews)

**Problem: Find the second-highest order total.**
```sql
SELECT DISTINCT total FROM orders
ORDER BY total DESC
OFFSET 1 LIMIT 1;

-- Alternative using DENSE_RANK (handles ties correctly)
SELECT total FROM (
  SELECT total, DENSE_RANK() OVER (ORDER BY total DESC) AS rnk
  FROM orders
) t
WHERE rnk = 2;
```

**Problem: Find duplicate emails in a customers table.**
```sql
SELECT email, COUNT(*)
FROM customers
GROUP BY email
HAVING COUNT(*) > 1;
```

**Problem: Delete duplicate rows, keeping only the earliest one.**
```sql
DELETE FROM customers a
USING customers b
WHERE a.email = b.email
AND a.id > b.id; -- keeps the row with the smallest id
```

**Problem: Find customers who ordered every product in a given category (relational division).**
```sql
SELECT o.customer_id
FROM orders o
JOIN order_items oi ON oi.order_id = o.id
JOIN products p ON p.id = oi.product_id
WHERE p.category = 'Electronics'
GROUP BY o.customer_id
HAVING COUNT(DISTINCT p.id) = (
  SELECT COUNT(*) FROM products WHERE category = 'Electronics'
);
```

**Problem: Find the month-over-month growth rate in revenue.**
```sql
WITH monthly AS (
  SELECT DATE_TRUNC('month', created_at) AS month, SUM(total) AS revenue
  FROM orders
  GROUP BY month
)
SELECT
  month, revenue,
  LAG(revenue) OVER (ORDER BY month) AS prev_month_revenue,
  ROUND(100.0 * (revenue - LAG(revenue) OVER (ORDER BY month)) / LAG(revenue) OVER (ORDER BY month), 2) AS growth_pct
FROM monthly
ORDER BY month;
```

---

## 9. Query Optimization Checklist (Interview Talking Points)

1. Run `EXPLAIN ANALYZE` — check for sequential scans on large tables where an index scan would be expected.
2. Ensure indexes exist on foreign keys and frequently filtered/joined/sorted columns.
3. Avoid `SELECT *` in production code — fetch only needed columns (reduces I/O and network transfer).
4. Watch for implicit type casts in WHERE clauses (e.g., comparing a text column to an integer) — these can prevent index usage.
5. Prefer `EXISTS` over `IN` for correlated subqueries against large tables.
6. Use `LIMIT` with keyset pagination (`WHERE id > last_id`) instead of large `OFFSET` values for deep pagination.
7. Batch large `INSERT`/`UPDATE` operations rather than running them row-by-row in application code.
8. Keep `autovacuum` tuned appropriately for write-heavy tables to prevent bloat.
9. Use connection pooling (e.g., PgBouncer) in production to avoid connection overhead under high concurrency.

---

## How to Use This Guide
- **Beginner/mid-level interviews**: focus on normalization, keys/constraints, basic-to-intermediate queries (filtering, joins, aggregation, subqueries).
- **Senior interviews**: indexing strategy (including partial/covering indexes), window functions, query optimization reasoning with `EXPLAIN ANALYZE`, and replication/backup concepts.
- Practice writing the queries in Part 2 by hand rather than just reading them — interviewers frequently ask you to write SQL on a whiteboard or shared doc live.
- Pairs well with the companion file **postgresql-acid-and-queries.md** for transaction/isolation-level depth.
