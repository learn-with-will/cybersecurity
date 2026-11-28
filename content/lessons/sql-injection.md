---
slug: sql-injection
title: "SQL injection and parameterized queries"
topic: injection
kind: task
summary: "Why building SQL queries with string concatenation lets attackers alter your query, and how parameterized queries stop SQL injection completely."
goal: "Fix vulnerable string-concatenated SQL queries with parameterized queries and allow-list dynamic identifiers."
requires: [web-trust-boundaries]
tags: [injection, sql-injection, owasp, parameterized-queries]
related: [command-injection-and-validation, web-trust-boundaries]
---
## Why you need it

> **Key idea:** Injection happens whenever **untrusted data** is mixed into a **command string**.

Corner Café's ordering API lets customers search the menu by drink name. A developer writes a quick SQL query by gluing the user's input straight into the query string. For `"Latte"`, the query returns one row. For `' OR '1'='1`, the query returns the entire table—or worse, exposes internal columns like wholesale drink costs.

**Injection** is **A05:2025** in the OWASP Top 10:2025 (it was A03 in 2021). Although SQL injection is decades old, it stays dangerous because one unparameterized query can leak or overwrite an entire database.

> **SQL injection:** an attack where untrusted input changes the structure of a database query instead of staying plain data.

## Why string concatenation breaks

> **Key idea:** A database parser cannot tell **your SQL** from **user input** once you join them into one string.

Look at what happens when the server builds a query by concatenation:

```sql
-- Intended query when search is "Latte"
SELECT id, name, price FROM drinks WHERE name = 'Latte'

-- Resulting query when search is "' OR '1'='1"
SELECT id, name, price FROM drinks WHERE name = '' OR '1'='1'
```

The single quote in the user's input closes the string literal early. The database then parses `OR '1'='1'` as SQL logic, which evaluates to true for every row.

With a `UNION SELECT` input such as `' UNION SELECT id, name, secret_cost FROM drinks --`, the attacker appends a second query and comments out the trailing quote with `--`, reading columns your endpoint never meant to return.

## Parameterized queries

> **Key idea:** Send the **SQL template** and the **user values** separately so input can never become SQL syntax.

> **Parameterized query:** a query written with placeholders (such as `?` or `%s`) where user values are bound separately by the database driver as pure data. Also called a **prepared statement**.

Step through the difference between concatenation and parameterization:

```sequence
@steps
actor app: Café API | cafe_lookup.py @blue
actor db: Database | SQLite engine @green
app -> db: Sends SQL template | WHERE name = ?
= The database compiles the query structure first, knowing `?` is strictly a data slot.
app -> db: Sends bound value | "' OR '1'='1"
= The driver transmits the user string separately, never spliced into the SQL text.
note db: Matches literal text | no drink has that name @amber
= The quotes and `OR` are treated as ordinary characters, not SQL keywords.
db --> app: Returns empty list | []
= The attack fails completely without any brittle character filtering.
```

> **You might think:** stripping single quotes or blocking the word `SELECT` is enough to stop SQL injection.
>
> **Actually:** deny-lists are routinely bypassed with encoding tricks, alternative syntax, or numeric fields that need no quotes at all. **Parameterized queries** are the primary, reliable defense.

## Try it

Compare the vulnerable and safe lookup functions in Python's built-in `sqlite3` module (tested on Python 3.11):

```python
# app/cafe_lookup.py (vulnerable)
import sqlite3

def find_drink_unsafe(conn: sqlite3.Connection, search: str):
    # VULNERABLE: user input is spliced into the SQL string
    query = "SELECT id, name, price FROM drinks WHERE name = '" + search + "'"
    return conn.execute(query).fetchall()
```

```python
# app/cafe_lookup_safe.py (fixed)
import sqlite3

def find_drink_safe(conn: sqlite3.Connection, search: str):
    # SAFE: '?' is a placeholder; search is bound separately as data
    return conn.execute(
        "SELECT id, name, price FROM drinks WHERE name = ?",
        (search,),
    ).fetchall()
```

Notice the trailing comma in `(search,)`: Python requires a tuple (or list) for the parameter sequence.

**Step 1. Run a normal lookup (`"Latte"`).** Both functions return the same single row:

```text
unsafe: [(3, 'Latte', 4.5)]
safe:   [(3, 'Latte', 4.5)]
```

**Step 2. Test the boolean injection shape (`"' OR '1'='1"`).** The concatenated version dumps every drink in the menu, while the parameterized version searches for a drink literally named `' OR '1'='1` and returns nothing:

```text
unsafe: [(1, 'Espresso', 3.0), (2, 'Cappuccino', 4.0), (3, 'Latte', 4.5), (4, 'Mocha', 5.0)]
safe:   []
```

**Step 3. Test the `UNION` shape (`"' UNION SELECT id, name, secret_cost FROM drinks --"`).** The unsafe query leaks the hidden wholesale `secret_cost` column; the safe query returns `[]`:

```text
unsafe: [(1, 'Espresso', 0.45), (2, 'Cappuccino', 0.7), (3, 'Latte', 0.8), (4, 'Mocha', 0.95)]
safe:   []
```

The same rule works for `LIKE` prefix searches—build the wildcard pattern in Python and pass the whole pattern as the bound parameter:

```python
# app/cafe_search.py
def search_by_prefix(conn: sqlite3.Connection, prefix: str):
    return conn.execute(
        "SELECT id, name, price FROM drinks WHERE name LIKE ?",
        (prefix + "%",),
    ).fetchall()
```

Passing `"La"` returns `[(3, 'Latte', 4.5)]`; passing `"' OR '1'='1"` returns `[]`.

## Dynamic sorting and least privilege

> **Key idea:** When a query needs a dynamic **column or table name**, map user input through a strict **allow-list**.

Placeholders (`?`, `$1`, `%s`) only work for **values**, not SQL identifiers such as `ORDER BY` column names or table names. If Corner Café lets users sort the menu by `name` or `price`, never interpolate the raw query parameter into `ORDER BY`. Map it through an allow-list dictionary instead:

> **Allow-list:** a fixed list of known-safe values where anything not on the list is rejected or replaced with a safe default.

```python
# app/cafe_sort.py
ALLOWED_SORT = {"name": "name", "price": "price"}

def list_drinks_sorted(conn: sqlite3.Connection, sort_by: str):
    column = ALLOWED_SORT.get(sort_by, "name")
    return conn.execute(
        f"SELECT id, name, price FROM drinks ORDER BY {column}"
    ).fetchall()
```

If an attacker sends `"price; DROP TABLE drinks--"`, `ALLOWED_SORT.get(...)` falls back to `"name"` and returns the drinks sorted alphabetically by name—the attacker's string never reaches SQL at all.

As a second layer (defense in depth), connect the web app with a **least-privilege database account**. A public menu search endpoint only needs `SELECT` on `drinks`; it should never connect as a database admin that can `DROP TABLE` or read payroll tables.

## Common mistakes

- **Using Python f-strings or `.format()` inside `conn.execute(...)`.** Writing `conn.execute(f"SELECT ... WHERE name = '{search}'")` is still string concatenation. Always pass values as the second argument to `execute()`.
- **Assuming an ORM makes SQL injection impossible.** ORMs parameterize normal queries, but raw escape hatches (such as `raw()`, `execute()`, or unescaped `order_by` strings) reintroduce injection immediately.
- **Relying on escaping or a deny-list of characters.** Escaping rules vary by database and encoding, and numeric fields (`WHERE id = ` + `user_id`) need no quotes to inject. Parameterize values instead.
- **Skipping the trailing comma in single-item Python tuples.** Writing `(search)` instead of `(search,)` passes a plain string rather than a 1-element tuple, causing `sqlite3` to treat each character as a separate parameter and raise `ProgrammingError`.

## Recap

- SQL injection occurs when untrusted input is concatenated into a SQL string and parsed as code (OWASP A05:2025).
- **Parameterized queries (prepared statements)** send the SQL structure and user data separately, stopping value-based SQL injection.
- Use a strict **allow-list** whenever a query must pick a dynamic column name, table name, or sort direction.
- Combine parameterized queries with a **least-privilege database account** to limit blast radius.

**You can now stop SQL injection at the root.** Next, lesson 10.2 applies the exact same data-versus-code rule to OS command injection and shows where input validation actually belongs.
