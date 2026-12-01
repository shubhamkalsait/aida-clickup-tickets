### INTRO

"Hey Cloudies, welcome to the Journey to Data Analytics. Today we are going to see The language of Database - SQL and Your First SQL Query: SELECT * Explained as 'Show Me Everything', Create, Alter & Drop: Building Databases and Tables with DDL, SQL Data Types Made Simple: INT, DECIMAL, VARCHAR, DATE & DATETIME, SQL Constraints Explained: PRIMARY KEY, FOREIGN KEY, NOT NULL, UNIQUE, DEFAULT, CHECK, ENUM & AUTO_INCREMENT, Selecting Specific Columns in SQL, and SQL WHERE Filters Step by Step: =, !=, >, >=, <, <=, AND, OR, BETWEEN, NOT."

---

### Slide-by-Slide Output Format

#### Slide 1
Slide Title: The language of Database - SQL  
Subtitle: Your First SQL Query: SELECT * Explained as 'Show Me Everything'  
Script:  
- **Speaking to Databases in Plain English:**
  - **SQL (Structured Query Language)** is the universal language used to ask questions and manage data inside relational databases like MySQL.
  - Unlike Python or C++, SQL is **declarative**: you don't tell the database *how* to loop through rows on disk—you simply describe *what* data you want, and the database engine fetches it for you!
- **Your Very First Query: `SELECT * FROM table_name;`:**
  - Read it like an English sentence: **"Show me everything from the `customers` table."**
  - **`SELECT`:** Tells the database which columns you want to display.
  - **`*` (Asterisk / Wildcard):** Means **"ALL columns"**—every single field in the table.
  - **`FROM customers`:** Specifies which table to pull data from.
  - **`;` (Semicolon):** Marks the official end of the SQL statement (like a period at the end of a sentence).
- **Code Demonstration:**
  - ```sql
    -- Show every column and every row from the customers table
    SELECT * FROM customers;
    ```

Visuals: An annotated anatomy card of `SELECT * FROM customers;`: `SELECT` ("Action: Show me"), `*` ("Wildcard: All Columns"), `FROM customers` ("Target Table"), and `;` ("End of Command"), paired with a sample output grid displaying all columns and rows.

---

#### Slide 2
Slide Title: The language of Database - SQL  
Subtitle: Your First SQL Query: SELECT * Explained as 'Show Me Everything'  
Script:  
- **SQL Formatting & Case Rules:**
  - SQL keywords are **case-insensitive**: `select * from customers;` works identically to `SELECT * FROM customers;`.
  - **Industry Best Practice:** Always write SQL keywords in **`UPPERCASE`** (`SELECT`, `FROM`, `WHERE`) and table/column names in **`lowercase_snake_case`** (`customers`, `order_date`) so queries stay effortless to scan.
- **The Million-Row Warning (`LIMIT` to the Rescue!):**
  - Imagine running `SELECT * FROM transactions;` on a DMart or Amazon database holding **50 million rows**!
  - Fetching 50 million rows at once can freeze your laptop, overwhelm network bandwidth, and slow down the production database for real customers.
  - **Always preview large tables safely with `LIMIT`:**
- **Code Demonstration:**
  - ```sql
    -- Safe preview: Show all columns, but STOP after the first 5 rows!
    SELECT *
    FROM transactions
    LIMIT 5;
    ```

Visuals: A safety comparison card: Left panel shows `SELECT * FROM transactions;` triggering a massive flood of 50 million rows crashing a laptop screen. Right panel shows `SELECT * FROM transactions LIMIT 5;` acting as a tidy faucet dispensing exactly 5 sample rows cleanly.

---

#### Slide 3
Slide Title: The language of Database - SQL  
Subtitle: Create, Alter & Drop: Building Databases and Tables with DDL  
Script:  
- **What is DDL (Data Definition Language)?**
  - Before you can store customer bills or analyze sales, you must construct the empty database and its tables.
  - **DDL (Data Definition Language)** is the subset of SQL used to build, modify, and destroy database structures—think of it as **constructing the building and rooms before moving any furniture inside**.
- **Building from Scratch with `CREATE`:**
  - **1. `CREATE DATABASE`:** Creates a brand-new database container.
  - **2. `USE`:** Selects that database as your active workspace.
  - **3. `CREATE TABLE`:** Defines the table name and lists every column with its data type.
- **Code Demonstration:**
  - ```sql
    -- 1. Create a new database (only if it doesn't already exist)
    CREATE DATABASE IF NOT EXISTS retail_store;

    -- 2. Step inside the database workspace
    USE retail_store;

    -- 3. Construct the 'products' table structure
    CREATE TABLE products (
        product_id INT,
        product_name VARCHAR(100),
        price DECIMAL(10, 2)
    );
    ```

Visuals: A construction blueprint diagram: Step 1 (`CREATE DATABASE retail_store`) draws a fenced plot of land. Step 2 (`USE retail_store`) steps inside the gate. Step 3 (`CREATE TABLE products`) builds a clean, empty 3-column shelf ready to hold data.

---

#### Slide 4
Slide Title: The language of Database - SQL  
Subtitle: Create, Alter & Drop: Building Databases and Tables with DDL  
Script:  
- **Renovating & Demolishing Structures: `ALTER` and `DROP`:**
  - Business needs evolve constantly! What if you already have 10,000 products stored and realize you need a new `brand` column? You don't delete the table—you **renovate** it with `ALTER TABLE`.
- **1. `ALTER TABLE` (Renovating Without Losing Data):**
  - `ADD COLUMN`: Adds a new column to an existing table.
  - `MODIFY COLUMN`: Changes a column's data type or size.
  - `DROP COLUMN`: Removes an unwanted column permanently.
- **2. `DROP` (The Demolition Wrecking Ball — Use With Caution!):**
  - `DROP TABLE products;` and `DROP DATABASE retail_store;` **permanently erase the structure AND every single row inside**, with no "Undo" button!
- **Code Demonstration:**
  - ```sql
    -- Renovate: Add a new 'category' column to existing products table
    ALTER TABLE products
    ADD COLUMN category VARCHAR(50);

    -- Expand text length for product_name
    ALTER TABLE products
    MODIFY COLUMN product_name VARCHAR(150);

    -- Demolish (WARNING: Permanently deletes table and all its data!)
    DROP TABLE IF EXISTS old_temp_products;
    ```

Visuals: A building renovation comparison: Left side shows `ALTER TABLE` adding an extension room (`category` column) onto an existing house while keeping all furniture safely inside. Right side shows `DROP TABLE` as a giant wrecking ball marked with a red skull warning sign: "Permanent Deletion — No Undo!".

---

#### Slide 5
Slide Title: The language of Database - SQL  
Subtitle: SQL Data Types Made Simple: INT, DECIMAL, VARCHAR, DATE & DATETIME  
Script:  
- **Choosing the Right Storage Box for Numbers and Text:**
  - Assigning accurate data types keeps databases fast, saves storage, and prevents mathematical errors.
- **1. `INT` (Whole Numbers):**
  - Stores positive or negative integers with zero decimal places.
  - *Best for:* IDs, item counts, age, inventory stock (`stock_qty = 45`).
- **2. `DECIMAL(p, s)` (Exact Decimal Numbers — Crucial for Money!):**
  - `p` = total digits allowed; `s` = digits after the decimal point.
  - **Example:** `DECIMAL(10, 2)` holds up to 10 total digits with exact 2-decimal precision (e.g., `99999999.99`).
  - *Why not `FLOAT` for prices?* Floating-point math can introduce tiny rounding glitches (`19.990000001`). Always use `DECIMAL` for currency, salaries, and tax!
- **3. `VARCHAR(n)` (Variable-Length Text):**
  - Stores text up to `n` characters, using only as much space as the actual string needs (e.g., `VARCHAR(100)` for names, emails, or cities).

Visuals: A 3-compartment precision storage tray: Box 1 (`INT`: whole blocks `42`, `100`), Box 2 (`DECIMAL(10, 2)`: crisp bank coins `499.99` labeled "Exact Money Math — Never Use FLOAT"), Box 3 (`VARCHAR(100)`: flexible elastic pouch holding `"Bengaluru"` without wasting extra empty space).

---

#### Slide 6
Slide Title: The language of Database - SQL  
Subtitle: SQL Data Types Made Simple: INT, DECIMAL, VARCHAR, DATE & DATETIME  
Script:  
- **Capturing Calendar Dates & Exact Timestamps:**
  - Never store dates as plain text (`"01/12/2026"`)—if you do, SQL cannot sort chronologically or calculate days between orders!
- **4. `DATE` (Calendar Date Only):**
  - Strictly formatted as **`'YYYY-MM-DD'`** (e.g., `'2026-12-01'`).
  - *Best for:* Birthdays, joining dates, invoice due dates.
- **5. `DATETIME` (Exact Date + Time Down to the Second):**
  - Strictly formatted as **`'YYYY-MM-DD HH:MM:SS'`** (e.g., `'2026-12-01 13:25:40'`).
  - *Best for:* Checkout timestamps, login logs, support ticket events.
- **Putting All 5 Data Types Together:**
  - ```sql
    CREATE TABLE customer_orders (
        order_id INT,
        customer_name VARCHAR(80),
        total_amount DECIMAL(10, 2),
        delivery_date DATE,
        ordered_at DATETIME
    );
    ```

Visuals: A split calendar-and-clock comparison card: Left side shows a wall calendar page displaying `'2026-12-01'` labeled `DATE (YYYY-MM-DD)`. Right side shows a calendar synced with a digital stopwatch displaying `'2026-12-01 13:25:40'` labeled `DATETIME (YYYY-MM-DD HH:MM:SS)`, feeding cleanly into a `CREATE TABLE customer_orders` blueprint.

---

#### Slide 7
Slide Title: The language of Database - SQL  
Subtitle: SQL Constraints Explained: PRIMARY KEY, FOREIGN KEY, NOT NULL, UNIQUE, DEFAULT, CHECK, ENUM & AUTO_INCREMENT  
Script:  
- **Data Guardrails (Constraints) — Identity & Uniqueness:**
  - **Constraints** are automated bouncers standing at your table's front door, rejecting bad, incomplete, or duplicate data before it ever enters the table!
- **1. `PRIMARY KEY`:** Uniquely identifies every row (`UNIQUE` + `NOT NULL` combined).
- **2. `AUTO_INCREMENT`:** MySQL's automatic ticket dispenser—automatically assigns `1, 2, 3...` to each new row so you never track IDs manually!
- **3. `NOT NULL`:** Makes a column **mandatory**. Attempting to leave it blank throws an immediate error.
- **4. `UNIQUE`:** Guarantees no two rows share the exact same value (ideal for `email` or `phone_number`).
- **5. `FOREIGN KEY`:** Links a column safely to a `PRIMARY KEY` in another table, blocking orphan records for nonexistent parents!
- **Code Demonstration:**
  - ```sql
    CREATE TABLE customers (
        customer_id INT PRIMARY KEY AUTO_INCREMENT,
        full_name VARCHAR(100) NOT NULL,
        email VARCHAR(120) NOT NULL UNIQUE
    );
    ```

Visuals: A nightclub bouncer / security checkpoint diagram guarding a database table: Bouncer 1 (`AUTO_INCREMENT` + `PRIMARY KEY`) stamps sequential golden ID badges `1, 2, 3`. Bouncer 2 (`NOT NULL`) blocks blank forms. Bouncer 3 (`UNIQUE`) rejects duplicate emails. Bouncer 4 (`FOREIGN KEY`) verifies valid parent IDs.

---

#### Slide 8
Slide Title: The language of Database - SQL  
Subtitle: SQL Constraints Explained: PRIMARY KEY, FOREIGN KEY, NOT NULL, UNIQUE, DEFAULT, CHECK, ENUM & AUTO_INCREMENT  
Script:  
- **Value & Business Rule Constraints (`DEFAULT`, `CHECK`, `ENUM`):**
  - Beyond IDs and uniqueness, SQL lets you enforce smart business rules right inside the table schema:
- **6. `DEFAULT`:** Supplies a fallback value automatically if no value is provided during insertion (e.g., `created_at` or `country DEFAULT 'India'`).
- **7. `CHECK`:** Evaluates a boolean rule on incoming values—if `False`, rejects the insert (e.g., `CHECK (price > 0)` prevents negative prices!).
- **8. `ENUM`:** Restricts a column strictly to a fixed dropdown menu of allowed strings (e.g., `ENUM('Pending', 'Shipped', 'Delivered')`), eliminating typos like `"Shiped"`!
- **Complete Production-Ready Table Example:**
  - ```sql
    CREATE TABLE orders (
        order_id INT PRIMARY KEY AUTO_INCREMENT,
        customer_id INT NOT NULL,
        order_total DECIMAL(10, 2) NOT NULL CHECK (order_total >= 0),
        order_status ENUM('Pending', 'Shipped', 'Delivered') DEFAULT 'Pending',
        FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
    );
    ```

Visuals: A 3-rule automated validation machine: Rule 1 (`DEFAULT 'Pending'`) stamps an empty status box automatically. Rule 2 (`CHECK (order_total >= 0)`) rejects `-50.00` with a red buzzer. Rule 3 (`ENUM`) displays a locked dropdown selector with only `'Pending'`, `'Shipped'`, and `'Delivered'` options.

---

#### Slide 9
Slide Title: The language of Database - SQL  
Subtitle: Selecting Specific Columns in SQL  
Script:  
- **Why Professionals Stop Using `SELECT *` in Production:**
  - Real enterprise tables often contain **40 to 100+ columns**—internal audit IDs, long notes, encrypted tokens, and legacy flags.
  - Using `SELECT *` pulls unnecessary clutter onto your screen, wastes memory, and slows down queries dramatically.
- **Ordering Strictly What You Need:**
  - Think of dining at a buffet versus ordering à la carte: instead of carrying every single dish in the kitchen to your table (`SELECT *`), ask strictly for the exact columns you need by separating them with commas!
- **Syntax & Code Demonstration:**
  - ```sql
    -- Fetch ONLY customer names, emails, and cities (in your preferred order!)
    SELECT full_name, email, city
    FROM customers;
    ```
- **Bonus Benefit:** Notice that the columns appear in the **exact left-to-right order** you list them in your `SELECT` clause—even if their original order inside the table was different!

Visuals: A wide 12-column database table passing through a clean column selector lens: Only 3 highlighted columns (`full_name`, `email`, `city`) pass through into a crisp, focused 3-column output report, leaving 9 noisy internal columns behind.

---

#### Slide 10
Slide Title: The language of Database - SQL  
Subtitle: Selecting Specific Columns in SQL  
Script:  
- **Polishing Reports with Column Aliases (`AS`) & `DISTINCT`:**
  - Database columns often have technical names (`cust_nm`, `amt_inr`). When presenting to leadership, give them clean, human-readable headers using **`AS`**.
- **1. Renaming Output Headers with `AS`:**
  - Does **not** alter the actual table in the database—only renames the display header for that specific query result!
  - Use quotes if your alias contains spaces (`AS "Order Total"`).
- **2. Removing Duplicates with `SELECT DISTINCT`:**
  - Want a clean list of every unique city your customers live in, without `"Mumbai"` appearing 4,000 times? Place **`DISTINCT`** right after `SELECT`!
- **Code Demonstration:**
  - ```sql
    -- Rename columns cleanly for a stakeholder report
    SELECT
        product_name AS Item,
        price AS "Unit Price (INR)"
    FROM products;

    -- List each unique city only once (no duplicates)
    SELECT DISTINCT city
    FROM customers;
    ```

Visuals: A dual-card output transformation: Top card shows `AS` neatly relabeling cryptic headers `product_name` $\rightarrow$ `Item` and `price` $\rightarrow$ `Unit Price (INR)`. Bottom card shows `DISTINCT` collapsing a list of 6 repeated city rows (`Mumbai, Pune, Mumbai, Delhi, Pune`) down to 3 unique values (`Mumbai, Pune, Delhi`).

---

#### Slide 11
Slide Title: The language of Database - SQL  
Subtitle: SQL WHERE Filters Step by Step: =, !=, >, >=, <, <=, AND, OR, BETWEEN, NOT  
Script:  
- **The Row-Level Bouncer: The `WHERE` Clause:**
  - Usually, you don't want all 100,000 rows—you want *only* orders above ₹1,000, or customers living in Bengaluru.
  - **`WHERE`** sits right after `FROM` and evaluates every row one by one: keeping only rows where the condition is `TRUE`.
- **The 6 Core Comparison Operators:**
  - **`=`** : Equal to (`WHERE city = 'Mumbai'` — *Note: single `=`, NOT `==` like Python!*).
  - **`!=`** (or `<>`): Not equal to (`WHERE status != 'Cancelled'`).
  - **`>`** / **`>=`**: Greater than / Greater than or equal to.
  - **`<`** / **`<=`**: Less than / Less than or equal to.
- **Important Syntax Rule:** Wrap text and dates in **single quotes** (`'Mumbai'`, `'2026-12-01'`), and leave numbers unquoted (`500`).
- **Code Demonstration:**
  - ```sql
    -- Exact text match (single '=' and single quotes)
    SELECT full_name, city FROM customers WHERE city = 'Mumbai';

    -- Numeric comparisons
    SELECT product_name, price FROM products WHERE price >= 500;
    SELECT order_id, order_status FROM orders WHERE order_status != 'Cancelled';
    ```

Visuals: A conveyor belt of rows approaching a filter scanner labeled `WHERE price >= 500`: Rows with prices `799` and `500` flash green and pass through into the final output table, while rows with `199` and `350` are filtered out cleanly.

---

#### Slide 12
Slide Title: The language of Database - SQL  
Subtitle: SQL WHERE Filters Step by Step: =, !=, >, >=, <, <=, AND, OR, BETWEEN, NOT  
Script:  
- **Combining Multiple Conditions with Logical Operators:**
  - Real analytical questions combine multiple rules at once:
- **1. `AND` (Strict — ALL conditions must be True):**
  - `WHERE city = 'Pune' AND age >= 25`
- **2. `OR` (Flexible — AT LEAST ONE condition must be True):**
  - `WHERE city = 'Mumbai' OR city = 'Delhi'`
- **3. `BETWEEN low AND high` (Inclusive Range Shorthand):**
  - Includes **both** endpoints (`>= 100 AND <= 500`): `WHERE price BETWEEN 100 AND 500`
- **4. `NOT` (Flips True to False):**
  - `WHERE NOT city = 'Mumbai'` (or `WHERE price NOT BETWEEN 100 AND 500`).
- **The Parentheses Precedence Trap (`AND` runs before `OR`!):**
  - Always wrap `OR` options inside parentheses `()` when mixing with `AND` so SQL evaluates your logic accurately!
- **Code Demonstration:**
  - ```sql
    -- Inclusive range filter using BETWEEN
    SELECT product_name, price FROM products
    WHERE price BETWEEN 100 AND 500;

    -- Mixing AND + OR safely using parentheses!
    SELECT * FROM customers
    WHERE (city = 'Mumbai' OR city = 'Pune') AND age >= 21;

    -- Excluding a category with NOT
    SELECT * FROM orders WHERE NOT order_status = 'Cancelled';
    ```

Visuals: A logic gate circuit board showing 4 filter blocks: `AND` (Series circuit — both gates must close), `OR` (Parallel circuit — either gate closes), `BETWEEN 100 AND 500` (Number line highlighted inclusively from 100 to 500 with solid endpoints), and a yellow caution box highlighting `(A OR B) AND C` parentheses safety.

---

### Outro

"And that is the complete picture of SQL—from your very first SELECT * query and DDL table creation to constraints, column selection, and WHERE filtering!

Today, we covered:
- Your first SQL query using SELECT * FROM table_name; and safely previewing massive tables using LIMIT.
- Constructing, modifying, and removing databases and tables with DDL commands: CREATE, ALTER, and DROP.
- Selecting the right SQL data types—INT, exact DECIMAL for currency, VARCHAR for text, and standardized DATE / DATETIME formats.
- Protecting data integrity right inside your tables with 8 essential constraints: PRIMARY KEY, FOREIGN KEY, NOT NULL, UNIQUE, DEFAULT, CHECK, ENUM, and AUTO_INCREMENT.
- Writing clean, fast queries by selecting specific columns, renaming headers with AS, and removing duplicates with DISTINCT.
- And slicing exact records step by step with WHERE comparison and logical operators (=, !=, >, >=, <, <=, AND, OR, BETWEEN, and NOT).

With these core SQL building blocks in your toolkit, you now speak the universal language of databases and can build, protect, and query real relational datasets with confidence!

Thank you so much for learning with us today.

Keep learning, keep experimenting, and keep building. See you in the next session, Cloudies!"
