# First Normal Form (1NF) — Restaurant Orders

## Goal

This document records, step by step, how the raw restaurant order data is converted
into **First Normal Form (1NF)**. For every change we make, this file explains:

1. the command that was run,
2. why it was needed,
3. what changed in the data, and
4. what the table looks like afterwards.

## Starting point

- Source file: `resturant-data.csv` (the file that was committed first).
- Shape: **50 orders**, **30 columns**, one CSV row per order.
- Candidate key: `order_id` (values `1001`–`1050`, all unique).

Example row (order `1001`):

| order_id | customer_name | food_items                     | item_quantities | item_prices |
| -------- | ------------- | ------------------------------ | --------------- | ----------- |
| 1001     | Rahul Sharma  | Margherita Pizza, Garlic Bread | 1,1             | 300,120     |

## Why the starting table is NOT in 1NF

1NF requires **one value per cell** — no lists, no repeating groups.

The table breaks that rule in the `food_items` columns:

- `food_items` holds a comma-separated list, e.g. `Margherita Pizza, Garlic Bread`.
- `item_quantities` holds `1,1` and `item_prices` holds `300,120`.
- These three lists are **positionally linked**: the first item's quantity is the
  first number in `item_quantities`, the second item's price is the second number in
  `item_prices`. A database cannot enforce that relationship, and simple queries
  like "find every order containing Garlic Bread" need string matching.
- Because an order can contain 2 or 3 items (see order `1002`), the number of
  values in a cell varies from row to row — a classic repeating group.

Related data-quality problems that the split will expose:

- Customer details are copied into every order. Customer `1` (Rahul Sharma) has
  phone `9876543201` in order `1001` but `9876543211` in order `1011`.
- Delivery partner details are copied into every order. Partner `200` (Suresh) has
  phone `9123456701` in order `1001` but `9123456706` in order `1006`.
- So changing one phone number would require updating many rows, and a customer
  with no orders cannot be stored at all. (These are the update/insert/delete
  anomalies that later normal forms address; 1NF only fixes the atomicity issue.)

## Command log

The SQL below is the actual work. Each command is explained in the steps that
follow, using this format:

### Step N — `<command>`

- **Command:**
- **Why:**
- **Change:**
- **Result:**

CREATE TABLE restaurant_orders_unf (
-- Order details
order_id BIGINT PRIMARY KEY,
order_date DATETIME,
order_status VARCHAR(50),

    -- Customer details
    customer_id BIGINT,
    customer_name VARCHAR(100),
    customer_email VARCHAR(150),
    customer_phone VARCHAR(20),

    -- Restaurant details
    restaurant_id BIGINT,
    restaurant_name VARCHAR(150),
    restaurant_address VARCHAR(500),
    cuisine_type VARCHAR(100),
    restaurant_rating DECIMAL(2,1),

    -- Food details (intentionally unnormalized)
    food_items VARCHAR(500),
    item_quantities VARCHAR(200),
    item_prices VARCHAR(200),

    -- Payment details
    payment_id BIGINT,
    payment_method VARCHAR(50),
    payment_status VARCHAR(50),
    transaction_id VARCHAR(100),

    -- Delivery details
    delivery_partner_id BIGINT,
    delivery_partner_name VARCHAR(100),
    delivery_partner_phone VARCHAR(20),
    delivery_address VARCHAR(500),

    -- Pricing details
    subtotal DECIMAL(10,2),
    delivery_fee DECIMAL(10,2),
    discount DECIMAL(10,2),
    tax DECIMAL(10,2),
    total_amount DECIMAL(10,2),

    -- Metadata
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
        ON UPDATE CURRENT_TIMESTAMP

);

### Step 1 — `CREATE TABLE restaurant_orders_unf`

- **Command:** creates the "unf" (unnormalized) table with all 30 columns from
  `resturant-data.csv`. `order_id BIGINT PRIMARY KEY` gives every order a unique
  identifier, and `created_at` / `updated_at` are filled in automatically by the
  database.
- **Why:** we first recreate the CSV exactly as it is, including its bad structure,
  so the improvement in 1NF is easy to see.
- **Change:** creates the table structure only; no rows yet.
- **Important:** `food_items`, `item_quantities` and `item_prices` are deliberately
  `VARCHAR` lists such as `'Margherita Pizza, Garlic Bread'`, `'1,1'`, `'300,120'`.
  One cell holds several values — that is the 1NF violation.
- **Result:** an empty table ready for the 50 orders.

INSERT INTO restaurant_orders_unf (
order_id, order_date, order_status,
customer_id, customer_name, customer_email, customer_phone,
restaurant_id, restaurant_name, restaurant_address,
cuisine_type, restaurant_rating,
food_items, item_quantities, item_prices,
payment_id, payment_method, payment_status, transaction_id,
delivery_partner_id, delivery_partner_name, delivery_partner_phone,
delivery_address,
subtotal, delivery_fee, discount, tax, total_amount
)
WITH RECURSIVE seq AS (
SELECT 1 AS n
UNION ALL
SELECT n + 1 FROM seq WHERE n < 50
)
SELECT
-- Order details
1000 + n,
DATE_ADD('2026-11-01', INTERVAL n DAY),
CASE MOD(n, 4)
WHEN 0 THEN 'DELIVERED'
WHEN 1 THEN 'DELIVERED'
WHEN 2 THEN 'PENDING'
ELSE 'CANCELLED'
END,

    -- Customer details
    1 + MOD(n - 1, 10),
    ELT(1 + MOD(n - 1, 10),
        'Rahul Sharma', 'Amit Verma', 'Priya Singh',
        'Neha Gupta', 'Rohit Kumar', 'Anjali Patel',
        'Vikas Mishra', 'Sneha Joshi', 'Arjun Mehta',
        'Pooja Agarwal'
    ),
    CONCAT('customer', 1 + MOD(n - 1, 10), '@gmail.com'),
    CONCAT('98765432', LPAD(MOD(n, 100), 2, '0')),

    -- Restaurant details
    10 + MOD(n - 1, 5),
    ELT(1 + MOD(n - 1, 5),
        'Dominos', 'Burger King', 'Biryani Blues',
        'Haldirams', 'Pizza Hut'
    ),
    ELT(1 + MOD(n - 1, 5),
        'FC Road, Pune', 'Baner, Pune',
        'Hinjewadi, Pune', 'Kothrud, Pune',
        'Viman Nagar, Pune'
    ),
    ELT(1 + MOD(n - 1, 5),
        'Italian', 'Fast Food', 'Hyderabadi',
        'North Indian', 'Italian'
    ),
    ELT(1 + MOD(n - 1, 5),
        4.2, 4.0, 4.4, 4.1, 4.3
    ),

    -- Food details (intentionally multiple values)
    CASE MOD(n - 1, 5)
        WHEN 0 THEN 'Margherita Pizza, Garlic Bread'
        WHEN 1 THEN 'Veg Burger, French Fries, Coke'
        WHEN 2 THEN 'Chicken Biryani, Raita'
        WHEN 3 THEN 'Paneer Thali, Gulab Jamun'
        WHEN 4 THEN 'Farmhouse Pizza, Pasta'
    END,

    CASE MOD(n - 1, 5)
        WHEN 0 THEN '1,1'
        WHEN 1 THEN '2,1,2'
        WHEN 2 THEN '1,1'
        WHEN 3 THEN '1,2'
        WHEN 4 THEN '1,1'
    END,

    CASE MOD(n - 1, 5)
        WHEN 0 THEN '300,120'
        WHEN 1 THEN '150,100,40'
        WHEN 2 THEN '280,40'
        WHEN 3 THEN '220,60'
        WHEN 4 THEN '350,100'
    END,

    -- Payment details
    5000 + n,
    CASE MOD(n, 3)
        WHEN 0 THEN 'UPI'
        WHEN 1 THEN 'CARD'
        ELSE 'CASH'
    END,
    CASE MOD(n, 4)
        WHEN 3 THEN 'FAILED'
        ELSE 'SUCCESS'
    END,
    CONCAT('TXN', LPAD(n, 6, '0')),

    -- Delivery details
    200 + MOD(n - 1, 5),
    ELT(1 + MOD(n - 1, 5),
        'Suresh', 'Ramesh', 'Aakash',
        'Manoj', 'Karan'
    ),
    CONCAT('91234567', LPAD(MOD(n, 100), 2, '0')),

    -- Delivery address
    ELT(1 + MOD(n - 1, 5),
        'Wakad, Pune', 'Baner, Pune',
        'Aundh, Pune', 'Kharadi, Pune',
        'Hinjewadi, Pune'
    ),

    -- Pricing details
    ELT(1 + MOD(n - 1, 5),
        420.00, 290.00, 320.00, 280.00, 450.00
    ),
    30.00,
    CASE MOD(n, 4)
        WHEN 0 THEN 40.00
        WHEN 1 THEN 20.00
        WHEN 2 THEN 30.00
        ELSE 0.00
    END,
    ROUND(
        ELT(1 + MOD(n - 1, 5),
            420.00, 290.00, 320.00, 280.00, 450.00
        ) * 0.05, 2
    ),
    ROUND(
        ELT(1 + MOD(n - 1, 5),
            420.00, 290.00, 320.00, 280.00, 450.00
        ) + 30.00
        - CASE MOD(n, 4)
            WHEN 0 THEN 40.00
            WHEN 1 THEN 20.00
            WHEN 2 THEN 30.00
            ELSE 0.00
          END
        + ELT(1 + MOD(n - 1, 5),
            420.00, 290.00, 320.00, 280.00, 450.00
          ) * 0.05, 2
    )

FROM seq;

### Step 2 — `INSERT INTO restaurant_orders_unf ... WITH RECURSIVE seq`

- **Command:** fills the table with 50 generated rows instead of importing the CSV.
  The recursive CTE `seq` produces `n = 1..50`, and each `n` becomes one order.
- **How the values are built:**
  - `1000 + n` gives `order_id` 1001-1050; `DATE_ADD('2026-11-01', INTERVAL n DAY)`
    gives dates from 2026-11-02 onwards.
  - `MOD(n, 4)` cycles the status: DELIVERED, DELIVERED, PENDING, CANCELLED.
  - `MOD(n - 1, 10)` cycles the 10 customers; `ELT(...)` supplies name, address-style
    values and phone as `CONCAT('98765432', LPAD(MOD(n, 100), 2, '0'))`.
  - `MOD(n - 1, 5)` cycles the 5 restaurants (ids 10-14), their cuisine and rating,
    the item lists, and the 5 delivery partners (ids 200-204).
  - `MOD(n, 3)` chooses the payment method; `MOD(n, 4)` makes every 4th payment FAILED.
  - `tax = subtotal * 0.05` and
    `total_amount = subtotal + delivery_fee - discount + tax`, rounded to 2 decimals.
  - `created_at` / `updated_at` are omitted, so the defaults from Step 1 apply.
- **Change:** 50 rows inserted, matching `resturant-data.csv`. For example, order
  1001 gets `food_items = 'Margherita Pizza, Garlic Bread'`,
  `item_quantities = '1,1'`, `item_prices = '300,120'`.
- **Result:** the unnormalized table is populated and ready to be split.

Now we'll convert this into 1NF.

what is 1nf?

**Answer:** a table is in First Normal Form when it has a key that identifies each
row and every cell holds a single (atomic) value — no lists and no repeating
groups. Here `order_id` already satisfies the key rule, but the food columns do
not: order 1002 stores three items in one cell
(`'Veg Burger, French Fries, Coke'` / `'2,1,2'` / `'150,100,40'`). The repeated
customer and restaurant details are a separate concern handled by higher normal
forms, not by 1NF.

CREATE TABLE order_items_1nf (
order_id BIGINT,
item_no INT,
food_item VARCHAR(150),
quantity INT,
item_price DECIMAL(10,2),

    PRIMARY KEY (order_id, item_no)

);

### Step 3 — `CREATE TABLE order_items_1nf`

- **Command:** creates a new table holding **one row per item of an order**, with a
  composite primary key `(order_id, item_no)`.
- **Why:** this is the 1NF fix. The three parallel lists are replaced by separate
  rows, and `item_no` remembers whether an item was first, second or third.
- **Change:** creates an empty table; `quantity` becomes `INT` and `item_price`
  becomes `DECIMAL(10,2)` instead of text.
- **Result:** a query like "find orders containing Coke" becomes a simple
  `WHERE food_item = 'Coke'` instead of searching inside a comma-separated string.

INSERT INTO order_items_1nf (
order_id,
item_no,
food_item,
quantity,
item_price
)
SELECT
r.order_id,
n.item_no,

    TRIM(
        SUBSTRING_INDEX(
            SUBSTRING_INDEX(r.food_items, ',', n.item_no),
            ',', -1
        )
    ),

    CAST(
        TRIM(
            SUBSTRING_INDEX(
                SUBSTRING_INDEX(r.item_quantities, ',', n.item_no),
                ',', -1
            )
        ) AS UNSIGNED
    ),

    CAST(
        TRIM(
            SUBSTRING_INDEX(
                SUBSTRING_INDEX(r.item_prices, ',', n.item_no),
                ',', -1
            )
        ) AS DECIMAL(10,2)
    )

FROM restaurant_orders_unf r

JOIN (
SELECT 1 AS item_no
UNION ALL SELECT 2
UNION ALL SELECT 3
) n
ON n.item_no <= (
1 + LENGTH(r.food_items) - LENGTH(REPLACE(r.food_items, ',', ''))
);

### Step 4 — `INSERT INTO order_items_1nf ...`

- **Command:** splits every order's three lists into individual item rows.
- **How it works:**
  - `SELECT 1 ... SELECT 2 ... SELECT 3` builds positions `item_no = 1,2,3`, the
    maximum number of items found in any order.
  - The join condition counts commas in `food_items`:
    `1 + LENGTH(food_items) - LENGTH(REPLACE(food_items, ',', ''))`. A 2-item order
    keeps positions 1-2; a 3-item order keeps 1-3.
  - `SUBSTRING_INDEX(SUBSTRING_INDEX(list, ',', n.item_no), ',', -1)` picks the nth
    value from each list. `TRIM` removes spaces, and `CAST` converts the quantity to
    `INT` and the price to `DECIMAL(10,2)`.
  - Using the same `item_no` against all three lists keeps name, quantity and price
    aligned by position.
- **Change:** 50 orders become **110 item rows** — the 5 patterns repeat 10 times
  and contain 2 + 3 + 2 + 2 + 2 = 11 items per group of 5 orders.
- **Examples:**
  - 1001 -> `(1001, 1, 'Margherita Pizza', 1, 300.00)` and
    `(1001, 2, 'Garlic Bread', 1, 120.00)`.
  - 1002 -> `(1002, 1, 'Veg Burger', 2, 150.00)`,
    `(1002, 2, 'French Fries', 1, 100.00)`, `(1002, 3, 'Coke', 2, 40.00)`.
- **Result:** every cell is atomic, so `order_items_1nf` is in 1NF.

SELECT \* FROM order_items_1nf
ORDER BY order_id, item_no;

### Step 5 — `SELECT * FROM order_items_1nf ORDER BY order_id, item_no`

- **Command:** displays the new rows grouped by order and in their original item
  order.
- **Why:** verification — confirms that no list survived the split and that the
  item sequence was preserved.
- **Result:** 110 rows, each with a unique `(order_id, item_no)` pair, so the
  composite key from Step 3 holds.

## Where this leaves us

`order_items_1nf` satisfies 1NF: one value per cell and a key on
`(order_id, item_no)`. The original `resturant-data.csv` and
`restaurant_orders_unf` still contain the comma-separated lists; they remain the
"before" picture for comparison. The duplicated customer, restaurant, payment and
delivery details are still present in that table and are dealt with in later
normal forms, not by 1NF.
