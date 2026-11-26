start with 2nf

First, remember what we achieved in 1NF:
- Every cell contains a single atomic value.
- No repeating groups.
- Every row is uniquely identifiable.
- Our order_items_1nf table has a composite primary key: (order_id, item_no).
Now comes the important question:

Can a table be in 1NF and still have redundant data?

Absolutely! That's what 2NF helps us solve.
1. Definition of 2NF
A table is in Second Normal Form (2NF) if:
1. It is already in 1NF.
2. It has no partial functional dependencies.
Let's understand the second condition.


define partial dependency with example

**Partial dependency, using these tables:** a non-key column depends on only *part* of
a composite primary key. In `order_items_1nf` the key is `(order_id, item_no)`.
`food_item`, `quantity` and `item_price` need **both** parts — they describe one item
of one order. But `customer_name` or `restaurant_name` would need only `order_id`; if
they were stored in the item table, the same order's customer and restaurant would be
repeated on every item row. That repetition is the partial dependency 2NF removes.

One nuance: `restaurant_orders_unf` has the single-column key `order_id`, so formally
its order-level columns are already fully dependent and it is in 2NF. These commands
demonstrate the separation explicitly: order-level facts go to `orders_2nf`, and
item-level facts stay in `order_items_2nf` with the composite key.

We'll use your existing restaurant_orders_unf and order_items_1nf tables.

Step 1 — Create the orders table
CREATE TABLE orders_2nf AS
SELECT DISTINCT
    order_id,
    order_date,
    customer_id,
    customer_name,
    restaurant_id,
    restaurant_name
FROM restaurant_orders_unf;

### Step 1a — `CREATE TABLE orders_2nf AS SELECT DISTINCT ...`

- **Command:** builds an order-level table from `restaurant_orders_unf`, keeping only
  the six columns that describe the order itself: `order_id`, `order_date`,
  `customer_id`, `customer_name`, `restaurant_id`, `restaurant_name`. `DISTINCT`
  collapses identical rows.
- **Why:** these facts belong to the order, not to each item. Storing them here means
  they exist once per order instead of being repeated with item data.
- **Change:** creates and fills `orders_2nf` with 50 rows (one per `order_id`, 1001 to
  1050). The food lists, pricing, payment and delivery columns are intentionally left
  out.
- **Result:** a table of unique orders, ready to have its key declared.


Add the primary key:
ALTER TABLE orders_2nf
ADD PRIMARY KEY (order_id);

### Step 1b — `ALTER TABLE orders_2nf ADD PRIMARY KEY (order_id)`

- **Command:** declares `order_id` as the primary key of `orders_2nf`.
- **Why:** `CREATE TABLE ... AS SELECT` copies rows and column types, but **not**
  keys or constraints, so the key has to be added separately. It guarantees one row
  per order and gives the later foreign key something to reference.
- **Change:** no data changes; `order_id` becomes unique and non-null.
- **Result:** every order in `orders_2nf` is formally uniquely identifiable.


Step 2 — Create the order items table
CREATE TABLE order_items_2nf AS
SELECT
    order_id,
    item_no,
    food_item,
    quantity,
    item_price
FROM order_items_1nf;

### Step 2a — `CREATE TABLE order_items_2nf AS SELECT ... FROM order_items_1nf`

- **Command:** copies the item rows created in 1NF into a new table with the same five
  columns: `order_id`, `item_no`, `food_item`, `quantity`, `item_price`.
- **Why:** item facts stay separate from order facts. Each row still describes exactly
  one item of one order, so every column depends on the full composite key.
- **Change:** creates `order_items_2nf` with the same 110 rows as `order_items_1nf`;
  no rows are dropped or duplicated.
- **Result:** the item side of the relationship is ready for its keys.


Add primary and foreign keys:
ALTER TABLE order_items_2nf
ADD PRIMARY KEY (order_id, item_no),
ADD CONSTRAINT fk_order_items
FOREIGN KEY (order_id)
REFERENCES orders_2nf(order_id);

### Step 2b — primary key and foreign key on `order_items_2nf`

- **Command:** makes `(order_id, item_no)` the composite primary key and makes
  `order_id` a foreign key referencing `orders_2nf(order_id)`.
- **Why:** `item_no` restarts at 1 for each order, so `order_id` alone is not enough
  to identify an item line — both columns are needed. The foreign key guarantees an
  item line cannot exist without its parent order.
- **Change:** no rows change; two constraints are added. This has to come after
  Step 1b, because a foreign key needs the referenced primary key to exist first.
- **Result:** the tables are linked and the relationship is enforced by the database.


6. Verify the relationship
Run:
SELECT
    o.order_id,
    o.customer_name,
    o.restaurant_name,
    oi.food_item,
    oi.quantity,
    oi.item_price
FROM orders_2nf o
JOIN order_items_2nf oi
    ON o.order_id = oi.order_id

### Step 3 — verification: `SELECT ... JOIN ...`

- **Command:** joins `orders_2nf` to `order_items_2nf` on `order_id` and displays order
  and item columns side by side.
- **Why:** proves the relationship works. Each item row pulls its customer and
  restaurant name from the single parent order row, instead of carrying copies.
- **Result:** 110 rows. Order 1001 appears once for `Margherita Pizza` and once for
  `Garlic Bread`, both showing `customer_name = 'Rahul Sharma'` from `orders_2nf`.

## Where this leaves us

- `orders_2nf` holds order-level facts with key `order_id`.
- `order_items_2nf` holds item-level facts with composite key `(order_id, item_no)`
  and a foreign key to `orders_2nf`.
- Every non-key column in `order_items_2nf` depends on the whole key, so there is no
  partial dependency — that is 2NF.
- Redundancy still remains in `orders_2nf` (customer and restaurant details repeat
  across orders) and in the original `restaurant_orders_unf`. That is what 3NF will
  address next.