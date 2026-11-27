# Indexing — Restaurant Orders

## Goal

This document records how an index changes the way MySQL finds rows. It continues
from the normalization work: we use `restaurant_orders_unf` (the 50-row
unnormalized table from `1NF.md`) and answer, step by step:

1. what indexes already exist,
2. what MySQL does when a column is **not** indexed,
3. what changes after `CREATE INDEX`,
4. and when an index does **not** help.

Each command follows the same format as the normalization files:

### Step N — `<command>`

- **Command:**
- **Why:**
- **Change:**
- **Result:**

## What an index is

An index is a separate, sorted structure (in MySQL usually a B-tree) that maps column
values to the rows that contain them — like the index at the back of a book. Without
one, MySQL must read every row and test the `WHERE` condition, which is called a
**full table scan**. With one, MySQL can jump straight to the matching rows.

The trade-off: every index speeds up reads on that column but must also be updated on
every `INSERT`, `UPDATE` and `DELETE`, and it takes disk space. Indexes are therefore
added for columns that are searched, joined or sorted often — not for every column.

## Starting point

- Table: `restaurant_orders_unf` (created and filled in `1NF.md`).
- Shape: **50 rows**, **30 columns**, primary key `order_id`.
- Search we want to speed up: find all orders for one customer, e.g.
  `WHERE customer_id = 5`.

## Command log

SHOW INDEX FROM restaurant_orders_unf;

### Step 1 — `SHOW INDEX FROM restaurant_orders_unf`

- **Command:** lists every index defined on the table, with its name, the columns it
  covers, and whether values must be unique.
- **Why:** before adding an index it helps to see what the database already created.
- **Change:** no data changes; this is a read-only inspection.
- **Result:** one index, named `PRIMARY`, on `order_id`. **A primary key
  automatically creates an index in MySQL**, and it is unique by definition. The
  `customer_id` column has no index yet.

SELECT *
FROM restaurant_orders_unf
WHERE customer_id = 5;

### Step 2 — the query without an index

- **Command:** returns every order belonging to customer `5`.
- **Why:** this is the query we want to make faster.
- **Change:** none; it only reads.
- **Result:** the orders for customer `5`. Because `customer_id` is not indexed,
  MySQL has no shortcut: it must inspect all 50 rows to find the matches. On a table
  this small that is instant, but the work grows linearly with the table — at one
  million orders it is a million row checks per query.

EXPLAIN
SELECT *
FROM restaurant_orders_unf
WHERE customer_id = 5;

### Step 3 — `EXPLAIN` before adding the index

- **Command:** asks MySQL to describe *how* it will run the query instead of running
  it. The important columns are `type`, `key`, `rows` and `filtered`.
- **Why:** `EXPLAIN` is the evidence that an index is needed. It shows the access
  method the optimizer chose.
- **Change:** none; `EXPLAIN` only reports the plan.
- **Result:** expected output:

  | type | possible_keys | key  | rows | filtered |
  | ---- | ------------- | ---- | ---- | -------- |
  | ALL  | NULL          | NULL | 50   | 10.00    |

  `type = ALL` means **full table scan**, `key = NULL` means no index was used, and
  `rows = 50` means MySQL expects to examine all 50 rows. `filtered = 10.00` is the
  optimizer's estimate that about 10% of them survive the `WHERE` — here that is
  roughly 5 orders, because 10 customers share the 50 orders.

CREATE INDEX idx_customer_id
ON restaurant_orders_unf(customer_id);

### Step 4 — `CREATE INDEX idx_customer_id`

- **Command:** builds an index named `idx_customer_id` on the `customer_id` column.
- **Why:** this is the fix for the full table scan. The index stores `customer_id`
  values in sorted order with a pointer to each matching row, so MySQL can seek to
  `5` directly instead of scanning.
- **Change:** no rows are added or removed, but MySQL builds a new B-tree over all 50
  rows. From now on every insert, update or delete of `customer_id` also maintains
  this index.
- **Result:** `customer_id` lookups can use an index. The index is **not** unique:
  many orders can share one customer.

EXPLAIN
SELECT *
FROM restaurant_orders_unf
WHERE customer_id = 5;

### Step 5 — `EXPLAIN` after adding the index

- **Command:** re-runs the same `EXPLAIN` from Step 3.
- **Why:** compares the plan before and after the index and proves the optimizer can
  now use it.
- **Change:** none; `EXPLAIN` only reports the plan.
- **Result:** expected output:

  | type | possible_keys  | key             | rows | filtered |
  | ---- | -------------- | --------------- | ---- | -------- |
  | ref  | idx_customer_id | idx_customer_id | 5    | 100.00   |

  `type = ref` means MySQL uses a non-unique index lookup, `key` names the index it
  chose, and `rows = 5` means it expects to read only the roughly 5 matching rows
  instead of all 50.

  **Caveat:** with only 50 rows the optimizer may still choose `type = ALL`, because
  scanning a tiny table is cheaper than the extra work of using an index. That is not
  a failure of the index — it is the optimizer making a cost-based decision. On a
  large table the index wins, and the plan shows `ref`. To see the index path on the
  small table anyway, compare with:

  EXPLAIN
  SELECT *
  FROM restaurant_orders_unf
  FORCE INDEX (idx_customer_id)
  WHERE customer_id = 5;

  `FORCE INDEX` is a diagnostic tool, not something to leave in application queries —
  let the optimizer choose in normal code.

SHOW INDEX FROM restaurant_orders_unf;

### Step 6 — verify the index exists

- **Command:** repeats the inspection from Step 1.
- **Why:** confirms the index was created with the intended name and column.
- **Change:** none; read-only.
- **Result:** two indexes now appear: `PRIMARY` on `order_id` and
  `idx_customer_id` on `customer_id`. `Non_unique = 1` for the new index, meaning
  duplicate customer IDs are allowed.

## Composite indexes and the leftmost prefix

An index can cover several columns, for example:

CREATE INDEX idx_customer_status
ON restaurant_orders_unf(customer_id, order_status);

This index can serve `WHERE customer_id = 5`, and it can serve
`WHERE customer_id = 5 AND order_status = 'DELIVERED'`, but it **cannot** efficiently
serve `WHERE order_status = 'DELIVERED'` on its own. That is the **leftmost prefix
rule**: a composite index is usable only when the query filters on a leading part of
the indexed columns. Column order in the index definition therefore matters.

## When an index helps — and when it does not

Indexes are a good fit when:

- a column appears often in `WHERE` (especially with selective values),
- a column is used to `JOIN` tables, such as `order_items_2nf.order_id` or
  `orders_3nf.customer_id` / `orders_3nf.restaurant_id`,
- a column is used in `ORDER BY` or `GROUP BY`.

Indexes are a poor fit when:

- the table is very small, as here — a scan is already cheap,
- the indexed column has very few distinct values (e.g. a boolean flag), because the
  index does not narrow the search much,
- the table is write-heavy and the column is rarely read, because every write must
  maintain the index.

## Where this leaves us

- `restaurant_orders_unf` has an automatic `PRIMARY` index on `order_id` and, after
  this lesson, `idx_customer_id` on `customer_id`.
- `EXPLAIN` before the index showed `type = ALL` (full scan); after the index it can
  show `type = ref` with far fewer rows examined — subject to the optimizer deciding
  a 50-row scan is cheaper.
- Indexes speed up reads but cost space and write time, so they are added for columns
  that are actually searched or joined.
- Normalization and indexing solve different problems: normalization removes
  redundancy and anomalies (1NF through BCNF), while indexing speeds up access to the
  normalized tables. Foreign-key columns in the normalized schema are the natural
  next candidates for indexes.
