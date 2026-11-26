Normal form	What it solves
1NF	Multiple values in a single cell
2NF	Partial dependencies
3NF	Transitive dependencies


A transitive dependency occurs when a non-key column depends on another non-key column instead of depending directly on the primary key.

**3NF rule:** a table is in Third Normal Form when it is already in 1NF and 2NF and
no non-key column depends on another non-key column. In `orders_2nf` the key is
`order_id`, yet `customer_name` depends on `customer_id` and `restaurant_name`
depends on `restaurant_id` — that is the chain
`order_id -> customer_id -> customer_name`.

Look at Rahul's records:
order_id	customer_id	customer_name
1001	1	Rahul
1003	1	Rahul
1005	1	Rahul

Rahul's name is stored repeatedly.

Imagine Rahul changes his name in the customer profile. We would need to update multiple order records.

This creates an update anomaly.

The same repetition also causes an insert anomaly (a customer with no orders cannot
be stored) and a delete anomaly (deleting a customer's last order loses their name).
The order IDs in these two illustrations are examples; the point is that the same
`customer_id` / `restaurant_id` is repeated across many orders.

The same problem exists with restaurant information:
order_id	restaurant_id	restaurant_name
1001	10	Domino's
1006	10	Domino's
1011	10	Domino's

The restaurant name depends on restaurant_id, not directly on order_id.

s removes the transitive dependencies from the orders table.

3NF removes them by moving each descriptive column into a table keyed by the column
it actually depends on: `customer_name` goes with `customer_id`, and
`restaurant_name` goes with `restaurant_id`. The orders table then keeps only keys
and order facts.

5. Let's implement 3NF in MySQL
We'll use the orders_2nf table we created earlier.

Step 1 — Create customers table
CREATE TABLE customers_3nf (
    customer_id BIGINT PRIMARY KEY,
    customer_name VARCHAR(100)
);

INSERT INTO customers_3nf
SELECT DISTINCT
    customer_id,
    customer_name
FROM orders_2nf;

### Step 1 — `customers_3nf`

- **Command:** creates `customers_3nf` with `customer_id` as primary key and a
  `customer_name` column, then fills it with the distinct `(customer_id,
  customer_name)` pairs from `orders_2nf`.
- **Why:** `customer_name` depends on `customer_id`, not on `order_id`. Leaving it in
  orders repeats it and makes a name change require updates to many order rows.
- **Change:** creates and populates 10 rows — one per customer (ids 1-10). `DISTINCT`
  prevents duplicates even though each customer appears in many orders.
- **Result:** customer data has a single home, keyed by `customer_id`.


Step 2 — Create restaurants table
CREATE TABLE restaurants_3nf (
    restaurant_id BIGINT PRIMARY KEY,
    restaurant_name VARCHAR(150)
);

INSERT INTO restaurants_3nf
SELECT DISTINCT
    restaurant_id,
    restaurant_name
FROM orders_2nf;

### Step 2 — `restaurants_3nf`

- **Command:** creates `restaurants_3nf` with `restaurant_id` as primary key and a
  `restaurant_name` column, then fills it with the distinct `(restaurant_id,
  restaurant_name)` pairs from `orders_2nf`.
- **Why:** just like the customer name, the restaurant name depends on
  `restaurant_id`, not on the order. The file's example shows restaurant `10`
  repeated across orders `1001`, `1006` and `1011`.
- **Change:** creates and populates 5 rows — one per restaurant (ids 10-14).
- **Result:** restaurant data is stored once and can be referenced by ID.


Step 3 — Create the new orders table
CREATE TABLE orders_3nf (
    order_id BIGINT PRIMARY KEY,
    order_date DATETIME,
    customer_id BIGINT,
    restaurant_id BIGINT,

    FOREIGN KEY (customer_id)
        REFERENCES customers_3nf(customer_id),

    FOREIGN KEY (restaurant_id)
        REFERENCES restaurants_3nf(restaurant_id)
);

### Step 3 — `CREATE TABLE orders_3nf`

- **Command:** creates the new orders table with `order_id` as primary key,
  `order_date`, `customer_id`, `restaurant_id`, and two foreign keys pointing to
  `customers_3nf` and `restaurants_3nf`.
- **Why:** now that names live in their own tables, orders only need the IDs to look
  them up. Keeping the names here would reintroduce the transitive dependency. The
  foreign keys also guarantee that an order cannot reference a missing customer or
  restaurant.
- **Change:** creates an empty table. Notice that `customer_name` and
  `restaurant_name` are gone.
- **Result:** orders contain only order facts and valid references. This step must
  come after Steps 1 and 2, because foreign keys need the parent tables to exist.


Step 4 — Transfer order data
INSERT INTO orders_3nf
SELECT
    order_id,
    order_date,
    customer_id,
    restaurant_id
FROM orders_2nf;

### Step 4 — transfer order data into `orders_3nf`

- **Command:** copies the four remaining order columns — `order_id`, `order_date`,
  `customer_id`, `restaurant_id` — from `orders_2nf`.
- **Why:** the rows must move into the new structure before the old table can be
  replaced.
- **Change:** inserts 50 rows; no customer or restaurant names are copied.
- **Result:** names are no longer repeated per order — they are fetched by joining
  through the foreign keys when needed.


6. Verify your 3NF tables
Check customers:
SELECT * FROM customers_3nf;


Check restaurants:
SELECT * FROM restaurants_3nf;


Check orders:
SELECT * FROM orders_3nf;

### Step 5 — verification queries

- **Commands:** three `SELECT *` statements, one for each new table.
- **Why:** confirms that each lookup table has exactly one row per entity and that
  no orders were lost in the transfer.
- **Result:** `customers_3nf` has 10 rows, `restaurants_3nf` has 5 rows, and
  `orders_3nf` has 50 rows. To display names again, join `orders_3nf` to
  `customers_3nf` and `restaurants_3nf` on their IDs.

## Where this leaves us

- `customers_3nf`: customer facts stored once, keyed by `customer_id`.
- `restaurants_3nf`: restaurant facts stored once, keyed by `restaurant_id`.
- `orders_3nf`: order facts plus foreign keys, with no transitive dependencies —
  that is 3NF.
- Together with `order_items_2nf` from the previous step, the order data is now
  split into 1NF item rows, 2NF order/item separation and 3NF lookup tables. The
  update, insert and delete anomalies described above are resolved for customer
  and restaurant names.

  SELECT * FROM orders_3nf;SELECT
    o.order_id,
    c.customer_id,
    c.customer_name,
    r.restaurant_id,
    r.restaurant_name,
    oi.food_item,
    oi.quantity,
    oi.item_price
FROM orders_3nf o
JOIN customers_3nf c
    ON o.customer_id = c.customer_id
JOIN restaurants_3nf r
    ON o.restaurant_id = r.restaurant_id
JOIN order_items_2nf oi
    ON o.order_id = oi.order_id
ORDER BY o.order_id, oi.item_no;