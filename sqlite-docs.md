# SQLite Official Documentation

SQLite is a self-contained, serverless, zero-configuration, transactional SQL
database engine. It is the most widely deployed database engine in the world,
embedded in all mobile phones, most computers, and countless other applications.
This documentation repository provides comprehensive guides, references, and
technical documentation for developers working with SQLite across all
programming languages and platforms.

The documentation covers everything from basic SQL syntax and C/C++ API
references to advanced topics like virtual filesystems, query optimization, and
custom extensions. It includes practical guides for integration with various
platforms (Android, .NET, TCL), performance tuning with pragmas and indexes,
full-text search capabilities, and specialized features like Write-Ahead Logging
(WAL), R-Tree spatial indexing, and JSON support.

## Core SQL Language Reference

### SQL Syntax and Data Types

SQLite implements a comprehensive SQL dialect with manifest typing where types
are associated with values rather than columns. The language supports standard
DDL/DML operations, transactions, and SQLite-specific features.

```sql
-- Creating tables with manifest typing
CREATE TABLE users (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    username TEXT NOT NULL UNIQUE,
    email TEXT,
    balance REAL DEFAULT 0.0,
    metadata BLOB,
    created_at INTEGER DEFAULT (strftime('%s', 'now'))
);

-- STRICT tables enforce rigid type checking
CREATE TABLE accounts (
    account_id INTEGER PRIMARY KEY,
    account_name TEXT NOT NULL,
    balance REAL NOT NULL
) STRICT;

-- Generated columns (virtual and stored)
CREATE TABLE products (
    price REAL,
    tax_rate REAL,
    total_price REAL GENERATED ALWAYS AS (price * (1 + tax_rate)) VIRTUAL,
    discounted REAL GENERATED ALWAYS AS (price * 0.9) STORED
);

-- WITHOUT ROWID optimization for smaller tables
CREATE TABLE settings (
    key TEXT PRIMARY KEY,
    value TEXT
) WITHOUT ROWID;

-- Indexes on expressions
CREATE INDEX idx_users_lower_email ON users(lower(email));
CREATE INDEX idx_products_total ON products(price * quantity);

-- Partial indexes for selective indexing
CREATE INDEX idx_active_users ON users(username) WHERE active = 1;

-- Row value comparisons
SELECT * FROM users WHERE (age, salary) > (25, 50000);
```

### Pragma Commands for Configuration

Pragma commands control SQLite performance, behavior, and database settings.
They can query database state or modify operational parameters at runtime.

```sql
-- Enable Write-Ahead Logging for better concurrency
PRAGMA journal_mode = WAL;

-- Configure cache size (negative = KB, positive = pages)
PRAGMA cache_size = -64000;  -- 64MB cache

-- Enable foreign key constraints
PRAGMA foreign_keys = ON;

-- Query database information
PRAGMA database_list;
PRAGMA table_info(users);
PRAGMA index_list(users);

-- Memory-mapped I/O configuration
PRAGMA mmap_size = 268435456;  -- 256MB

-- Optimize database file
PRAGMA optimize;
PRAGMA vacuum;
PRAGMA incremental_vacuum(100);

-- Security and integrity checks
PRAGMA integrity_check;
PRAGMA quick_check;
PRAGMA secure_delete = ON;

-- Query performance analysis
PRAGMA query_only = ON;
EXPLAIN QUERY PLAN SELECT * FROM users WHERE email LIKE '%@example.com';
```

### Core SQL Functions

SQLite provides built-in scalar functions for string manipulation, mathematical
operations, type conversions, and data processing.

```sql
-- String functions
SELECT
    length('Hello World'),              -- 11
    substr('Hello World', 7, 5),        -- 'World'
    replace('Hello World', 'World', 'SQLite'),  -- 'Hello SQLite'
    upper('hello'), lower('WORLD'),     -- 'HELLO', 'world'
    trim('  spaces  '),                 -- 'spaces'
    printf('User %d: %s', 42, 'Alice'); -- 'User 42: Alice'

-- Math functions
SELECT
    abs(-42),                   -- 42
    round(3.14159, 2),         -- 3.14
    random(),                  -- Random integer
    hex(randomblob(16)),       -- 32-char hex string
    pow(2, 10),                -- 1024.0
    sqrt(144);                 -- 12.0

-- Type checking and conversion
SELECT
    typeof(42),                         -- 'integer'
    typeof(3.14),                       -- 'real'
    typeof('text'),                     -- 'text'
    typeof(NULL),                       -- 'null'
    cast('123' AS INTEGER),             -- 123
    quote('It''s quoted');              -- '''It''s quoted'''

-- Conditional logic
SELECT
    username,
    CASE
        WHEN balance > 1000 THEN 'Premium'
        WHEN balance > 100 THEN 'Standard'
        ELSE 'Basic'
    END AS tier,
    ifnull(email, 'no-email@example.com') AS contact,
    nullif(balance, 0) AS non_zero_balance
FROM users;
```

### Date and Time Functions

SQLite handles dates and times as TEXT (ISO8601), REAL (Julian day numbers), or
INTEGER (Unix timestamps). The date/time functions provide comprehensive
temporal operations.

```sql
-- Current date/time in various formats
SELECT
    date('now'),                    -- '2025-10-12'
    time('now'),                    -- '14:30:45'
    datetime('now'),                -- '2025-10-12 14:30:45'
    strftime('%s', 'now'),          -- Unix timestamp
    julianday('now');               -- Julian day number

-- Date arithmetic
SELECT
    date('now', '+7 days'),                    -- One week from now
    date('now', '-1 month'),                   -- One month ago
    date('now', 'start of month'),             -- First day of current month
    date('now', 'start of year', '+9 months', 'start of month');  -- Oct 1st

-- Time formatting
SELECT
    strftime('%Y-%m-%d', 'now'),              -- '2025-10-12'
    strftime('%d/%m/%Y %H:%M', 'now'),        -- '12/10/2025 14:30'
    strftime('%W', 'now'),                    -- Week number
    strftime('%j', 'now');                    -- Day of year

-- Parsing and converting timestamps
SELECT
    datetime(1697123445, 'unixepoch'),                    -- From Unix timestamp
    datetime('2025-10-12T14:30:45', 'localtime'),        -- To local time
    datetime('2025-10-12 14:30:45', 'utc');              -- To UTC

-- Practical queries with dates
SELECT username,
       datetime(created_at, 'unixepoch') AS created_date,
       round((julianday('now') - julianday(created_at, 'unixepoch'))) AS days_since_created
FROM users
WHERE date(created_at, 'unixepoch') >= date('now', '-30 days');
```

### Aggregate Functions

Aggregate functions operate on groups of rows to produce summary values. SQLite
supports standard aggregates plus statistical functions.

```sql
-- Basic aggregates
SELECT
    COUNT(*) AS total_users,
    COUNT(DISTINCT email) AS unique_emails,
    SUM(balance) AS total_balance,
    AVG(balance) AS avg_balance,
    MIN(created_at) AS first_user,
    MAX(created_at) AS last_user
FROM users;

-- Grouped aggregates with HAVING
SELECT
    date(created_at, 'unixepoch', 'start of month') AS month,
    COUNT(*) AS new_users,
    AVG(balance) AS avg_balance
FROM users
GROUP BY month
HAVING new_users > 10
ORDER BY month DESC;

-- String aggregation
SELECT
    category,
    group_concat(product_name, ', ') AS products,
    group_concat(product_name, '|') AS pipe_separated
FROM products
GROUP BY category;

-- Statistical aggregates
SELECT
    COUNT(*) AS count,
    AVG(price) AS mean,
    SUM((price - avg_price) * (price - avg_price)) / COUNT(*) AS variance
FROM products, (SELECT AVG(price) AS avg_price FROM products);
```

### Window Functions

Window functions perform calculations across sets of rows related to the current
row without collapsing the result set like GROUP BY.

```sql
-- Ranking functions
SELECT
    username,
    balance,
    ROW_NUMBER() OVER (ORDER BY balance DESC) AS row_num,
    RANK() OVER (ORDER BY balance DESC) AS rank,
    DENSE_RANK() OVER (ORDER BY balance DESC) AS dense_rank,
    PERCENT_RANK() OVER (ORDER BY balance) AS percentile
FROM users;

-- Partitioned window functions
SELECT
    category,
    product_name,
    price,
    AVG(price) OVER (PARTITION BY category) AS category_avg,
    price - AVG(price) OVER (PARTITION BY category) AS price_diff,
    RANK() OVER (PARTITION BY category ORDER BY price DESC) AS rank_in_category
FROM products;

-- Running totals and moving averages
SELECT
    date,
    sales,
    SUM(sales) OVER (ORDER BY date ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS running_total,
    AVG(sales) OVER (ORDER BY date ROWS BETWEEN 6 PRECEDING AND CURRENT ROW) AS moving_avg_7day,
    LAG(sales, 1) OVER (ORDER BY date) AS prev_day_sales,
    LEAD(sales, 1) OVER (ORDER BY date) AS next_day_sales,
    sales - LAG(sales, 1) OVER (ORDER BY date) AS daily_change
FROM daily_sales
ORDER BY date;

-- NTILE for bucketing data
SELECT
    username,
    balance,
    NTILE(4) OVER (ORDER BY balance) AS quartile,
    NTILE(10) OVER (ORDER BY balance) AS decile
FROM users;
```

## JSON Functions and Operations

### JSON Creation and Manipulation

SQLite provides comprehensive JSON support for storing, querying, and
manipulating JSON data directly in SQL queries.

```sql
-- Creating JSON
SELECT json('{"name":"Alice","age":30}');
SELECT json_object('name', 'Alice', 'age', 30, 'active', 1);
SELECT json_array('apple', 'banana', 'cherry');
SELECT json_array(1, 2, 3, 4, 5);

-- Building complex JSON structures
SELECT json_object(
    'user', json_object('id', 1, 'name', 'Alice'),
    'preferences', json_object('theme', 'dark', 'language', 'en'),
    'tags', json_array('admin', 'verified')
);

-- Extracting JSON values
SELECT
    json_extract('{"name":"Alice","age":30}', '$.name') AS name,
    json_extract('{"user":{"id":1,"name":"Alice"}}', '$.user.id') AS user_id,
    json_extract('{"tags":["a","b","c"]}', '$.tags[1]') AS second_tag;

-- Shorthand operator ->
SELECT
    '{"name":"Alice","age":30}' -> '$.name' AS name,
    '{"user":{"id":1}}' -> '$.user.id' AS id,
    '{"user":{"id":1}}' ->> '$.user.id' AS id_as_text;

-- JSON modification
SELECT json_insert('{"a":1}', '$.b', 2);              -- {"a":1,"b":2}
SELECT json_replace('{"a":1,"b":2}', '$.a', 99);      -- {"a":99,"b":2}
SELECT json_set('{"a":1}', '$.b', 2, '$.a', 99);      -- {"a":99,"b":2}
SELECT json_remove('{"a":1,"b":2}', '$.b');           -- {"a":1}

-- JSON array operations
SELECT json_array_length('[1,2,3,4,5]');              -- 5
SELECT json_array_length('{"tags":["a","b"]}', '$.tags');  -- 2
```

### JSON Table Functions and Queries

JSON table functions enable querying JSON data as relational tables, allowing
JOIN operations and complex filtering.

```sql
-- json_each() to expand JSON arrays
SELECT key, value, type
FROM json_each('[1, "text", null, {"a":1}]');

-- json_tree() for recursive traversal
SELECT key, value, type, path, fullkey
FROM json_tree('{"name":"Alice","address":{"city":"NYC","zip":"10001"}}');

-- Practical JSON queries
CREATE TABLE events (
    id INTEGER PRIMARY KEY,
    data TEXT  -- JSON column
);

INSERT INTO events (data) VALUES
    ('{"user":"alice","action":"login","timestamp":1697123445}'),
    ('{"user":"bob","action":"purchase","amount":99.99,"timestamp":1697123500}'),
    ('{"user":"alice","action":"logout","timestamp":1697123600}');

-- Query JSON data
SELECT
    id,
    json_extract(data, '$.user') AS username,
    json_extract(data, '$.action') AS action,
    json_extract(data, '$.amount') AS amount
FROM events
WHERE json_extract(data, '$.user') = 'alice';

-- JSON aggregation
SELECT
    json_extract(data, '$.user') AS user,
    COUNT(*) AS event_count,
    json_group_array(json_extract(data, '$.action')) AS actions,
    json_group_object(id, json_extract(data, '$.action')) AS id_action_map
FROM events
GROUP BY user;

-- JSON_EACH with table joins
SELECT
    e.id,
    j.value AS tag
FROM events e, json_each(e.data, '$.tags') AS j
WHERE j.value = 'important';
```

## Full-Text Search (FTS5)

### FTS5 Virtual Table Creation

FTS5 provides advanced full-text search capabilities with ranking, phrase
queries, and Boolean operators for efficient content searching.

```sql
-- Create FTS5 table
CREATE VIRTUAL TABLE documents USING fts5(
    title,
    content,
    author,
    tokenize = 'porter ascii'
);

-- Create FTS5 with content table
CREATE TABLE articles (
    id INTEGER PRIMARY KEY,
    title TEXT,
    body TEXT,
    published INTEGER
);

CREATE VIRTUAL TABLE articles_fts USING fts5(
    title,
    body,
    content='articles',
    content_rowid='id'
);

-- Triggers to keep FTS index synchronized
CREATE TRIGGER articles_ai AFTER INSERT ON articles BEGIN
    INSERT INTO articles_fts(rowid, title, body) VALUES (new.id, new.title, new.body);
END;

CREATE TRIGGER articles_ad AFTER DELETE ON articles BEGIN
    INSERT INTO articles_fts(articles_fts, rowid, title, body) VALUES('delete', old.id, old.title, old.body);
END;

CREATE TRIGGER articles_au AFTER UPDATE ON articles BEGIN
    INSERT INTO articles_fts(articles_fts, rowid, title, body) VALUES('delete', old.id, old.title, old.body);
    INSERT INTO articles_fts(rowid, title, body) VALUES (new.id, new.title, new.body);
END;

-- Insert data
INSERT INTO documents (title, content, author) VALUES
    ('SQLite Tutorial', 'Learn how to use SQLite database effectively', 'John Doe'),
    ('Advanced SQL Queries', 'Master complex SQL queries and optimization', 'Jane Smith'),
    ('Database Design', 'Best practices for database schema design', 'John Doe');
```

### FTS5 Search Queries

FTS5 supports sophisticated query syntax including phrase matching, proximity
searches, Boolean operators, and result ranking.

```sql
-- Basic full-text search
SELECT * FROM documents WHERE documents MATCH 'sqlite';
SELECT * FROM documents WHERE documents MATCH 'database';

-- Phrase queries
SELECT * FROM documents WHERE documents MATCH '"database design"';

-- Boolean operators
SELECT * FROM documents WHERE documents MATCH 'sql OR query';
SELECT * FROM documents WHERE documents MATCH 'database NOT design';
SELECT * FROM documents WHERE documents MATCH 'sql AND (query OR tutorial)';

-- Column-specific searches
SELECT * FROM documents WHERE documents MATCH 'title:sqlite';
SELECT * FROM documents WHERE documents MATCH 'author:"John Doe"';

-- Prefix searches
SELECT * FROM documents WHERE documents MATCH 'data*';
SELECT * FROM documents WHERE documents MATCH 'optim*';

-- NEAR operator for proximity
SELECT * FROM documents WHERE documents MATCH 'NEAR(database design, 5)';

-- Ranking and sorting results
SELECT
    title,
    author,
    rank AS relevance
FROM documents
WHERE documents MATCH 'database'
ORDER BY rank;

-- BM25 ranking with custom weights
SELECT
    title,
    bm25(documents, 10.0, 5.0, 1.0) AS score
FROM documents
WHERE documents MATCH 'sql'
ORDER BY score;

-- Highlighting matches
SELECT
    title,
    highlight(documents, 1, '<b>', '</b>') AS highlighted_content
FROM documents
WHERE documents MATCH 'database';

-- Snippet extraction
SELECT
    title,
    snippet(documents, 1, '<mark>', '</mark>', '...', 20) AS snippet
FROM documents
WHERE documents MATCH 'sql'
ORDER BY rank
LIMIT 10;
```

## C/C++ API Programming Interface

### Database Connection Management

The SQLite C API provides functions for opening, configuring, and closing
database connections with extensive error handling.

```c
#include <sqlite3.h>
#include <stdio.h>
#include <stdlib.h>

int main() {
    sqlite3 *db;
    char *err_msg = NULL;
    int rc;

    // Open database (creates if doesn't exist)
    rc = sqlite3_open("test.db", &db);
    if (rc != SQLITE_OK) {
        fprintf(stderr, "Cannot open database: %s\n", sqlite3_errmsg(db));
        sqlite3_close(db);
        return 1;
    }

    // Open with flags for more control
    rc = sqlite3_open_v2(
        "test.db",
        &db,
        SQLITE_OPEN_READWRITE | SQLITE_OPEN_CREATE | SQLITE_OPEN_FULLMUTEX,
        NULL
    );

    // Configure database connection
    sqlite3_exec(db, "PRAGMA journal_mode=WAL", NULL, NULL, NULL);
    sqlite3_exec(db, "PRAGMA foreign_keys=ON", NULL, NULL, NULL);

    // Create table
    const char *sql_create =
        "CREATE TABLE IF NOT EXISTS users ("
        "    id INTEGER PRIMARY KEY AUTOINCREMENT,"
        "    name TEXT NOT NULL,"
        "    email TEXT UNIQUE,"
        "    age INTEGER"
        ");";

    rc = sqlite3_exec(db, sql_create, NULL, NULL, &err_msg);
    if (rc != SQLITE_OK) {
        fprintf(stderr, "SQL error: %s\n", err_msg);
        sqlite3_free(err_msg);
        sqlite3_close(db);
        return 1;
    }

    printf("Table created successfully\n");

    // Close database
    sqlite3_close(db);
    return 0;
}
```

### Prepared Statements and Parameter Binding

Prepared statements provide efficient, secure SQL execution with parameter
binding to prevent SQL injection attacks.

```c
#include <sqlite3.h>
#include <stdio.h>
#include <string.h>

int insert_user(sqlite3 *db, const char *name, const char *email, int age) {
    sqlite3_stmt *stmt;
    const char *sql = "INSERT INTO users (name, email, age) VALUES (?, ?, ?)";
    int rc;

    // Prepare statement
    rc = sqlite3_prepare_v2(db, sql, -1, &stmt, NULL);
    if (rc != SQLITE_OK) {
        fprintf(stderr, "Failed to prepare statement: %s\n", sqlite3_errmsg(db));
        return rc;
    }

    // Bind parameters (1-indexed)
    sqlite3_bind_text(stmt, 1, name, -1, SQLITE_TRANSIENT);
    sqlite3_bind_text(stmt, 2, email, -1, SQLITE_TRANSIENT);
    sqlite3_bind_int(stmt, 3, age);

    // Execute statement
    rc = sqlite3_step(stmt);
    if (rc != SQLITE_DONE) {
        fprintf(stderr, "Execution failed: %s\n", sqlite3_errmsg(db));
        sqlite3_finalize(stmt);
        return rc;
    }

    // Get last inserted row ID
    sqlite3_int64 last_id = sqlite3_last_insert_rowid(db);
    printf("Inserted user with ID: %lld\n", last_id);

    // Cleanup
    sqlite3_finalize(stmt);
    return SQLITE_OK;
}

int query_users(sqlite3 *db, int min_age) {
    sqlite3_stmt *stmt;
    const char *sql = "SELECT id, name, email, age FROM users WHERE age >= ? ORDER BY age";
    int rc;

    rc = sqlite3_prepare_v2(db, sql, -1, &stmt, NULL);
    if (rc != SQLITE_OK) {
        fprintf(stderr, "Failed to prepare statement: %s\n", sqlite3_errmsg(db));
        return rc;
    }

    sqlite3_bind_int(stmt, 1, min_age);

    // Iterate through results
    printf("ID\tName\t\tEmail\t\t\tAge\n");
    printf("--------------------------------------------------------\n");

    while ((rc = sqlite3_step(stmt)) == SQLITE_ROW) {
        int id = sqlite3_column_int(stmt, 0);
        const char *name = (const char *)sqlite3_column_text(stmt, 1);
        const char *email = (const char *)sqlite3_column_text(stmt, 2);
        int age = sqlite3_column_int(stmt, 3);

        printf("%d\t%-15s\t%-20s\t%d\n", id, name, email, age);
    }

    if (rc != SQLITE_DONE) {
        fprintf(stderr, "Query execution failed: %s\n", sqlite3_errmsg(db));
    }

    sqlite3_finalize(stmt);
    return rc;
}

// Handle NULL values
int query_with_nulls(sqlite3 *db) {
    sqlite3_stmt *stmt;
    const char *sql = "SELECT name, email FROM users";

    sqlite3_prepare_v2(db, sql, -1, &stmt, NULL);

    while (sqlite3_step(stmt) == SQLITE_ROW) {
        const char *name = (const char *)sqlite3_column_text(stmt, 0);

        // Check for NULL email
        if (sqlite3_column_type(stmt, 1) == SQLITE_NULL) {
            printf("%s: <no email>\n", name);
        } else {
            const char *email = (const char *)sqlite3_column_text(stmt, 1);
            printf("%s: %s\n", name, email);
        }
    }

    sqlite3_finalize(stmt);
    return SQLITE_OK;
}
```

### Transaction Management

Transactions ensure atomicity and consistency of database operations with
support for savepoints and nested transactions.

```c
#include <sqlite3.h>
#include <stdio.h>

int batch_insert_with_transaction(sqlite3 *db) {
    char *err_msg = NULL;
    int rc;

    // Begin transaction
    rc = sqlite3_exec(db, "BEGIN TRANSACTION", NULL, NULL, &err_msg);
    if (rc != SQLITE_OK) {
        fprintf(stderr, "Cannot begin transaction: %s\n", err_msg);
        sqlite3_free(err_msg);
        return rc;
    }

    // Prepare insert statement
    sqlite3_stmt *stmt;
    const char *sql = "INSERT INTO users (name, email, age) VALUES (?, ?, ?)";
    sqlite3_prepare_v2(db, sql, -1, &stmt, NULL);

    // Insert multiple rows
    const char *users[][3] = {
        {"Alice", "alice@example.com", "25"},
        {"Bob", "bob@example.com", "30"},
        {"Charlie", "charlie@example.com", "35"}
    };

    for (int i = 0; i < 3; i++) {
        sqlite3_bind_text(stmt, 1, users[i][0], -1, SQLITE_STATIC);
        sqlite3_bind_text(stmt, 2, users[i][1], -1, SQLITE_STATIC);
        sqlite3_bind_int(stmt, 3, atoi(users[i][2]));

        rc = sqlite3_step(stmt);
        if (rc != SQLITE_DONE) {
            fprintf(stderr, "Insert failed: %s\n", sqlite3_errmsg(db));
            sqlite3_finalize(stmt);
            sqlite3_exec(db, "ROLLBACK", NULL, NULL, NULL);
            return rc;
        }

        sqlite3_reset(stmt);
    }

    sqlite3_finalize(stmt);

    // Commit transaction
    rc = sqlite3_exec(db, "COMMIT", NULL, NULL, &err_msg);
    if (rc != SQLITE_OK) {
        fprintf(stderr, "Cannot commit: %s\n", err_msg);
        sqlite3_free(err_msg);
        sqlite3_exec(db, "ROLLBACK", NULL, NULL, NULL);
        return rc;
    }

    printf("Transaction completed successfully\n");
    return SQLITE_OK;
}

// Savepoint example for nested transactions
int nested_transaction_example(sqlite3 *db) {
    sqlite3_exec(db, "BEGIN TRANSACTION", NULL, NULL, NULL);

    // Do some work
    sqlite3_exec(db, "INSERT INTO users (name, age) VALUES ('Alice', 25)", NULL, NULL, NULL);

    // Create savepoint
    sqlite3_exec(db, "SAVEPOINT sp1", NULL, NULL, NULL);

    // More work that might fail
    int rc = sqlite3_exec(db, "INSERT INTO users (name, age) VALUES ('Bob', 30)", NULL, NULL, NULL);

    if (rc != SQLITE_OK) {
        // Rollback to savepoint
        sqlite3_exec(db, "ROLLBACK TO sp1", NULL, NULL, NULL);
        printf("Rolled back to savepoint\n");
    } else {
        // Release savepoint
        sqlite3_exec(db, "RELEASE sp1", NULL, NULL, NULL);
    }

    // Commit outer transaction
    sqlite3_exec(db, "COMMIT", NULL, NULL, NULL);
    return SQLITE_OK;
}
```

### BLOB Handling

SQLite efficiently stores and retrieves binary large objects (BLOBs) with
incremental I/O capabilities for large data.

```c
#include <sqlite3.h>
#include <stdio.h>
#include <string.h>

int insert_blob(sqlite3 *db, const void *data, int size) {
    sqlite3_stmt *stmt;
    const char *sql = "INSERT INTO files (name, data) VALUES (?, ?)";

    sqlite3_prepare_v2(db, sql, -1, &stmt, NULL);
    sqlite3_bind_text(stmt, 1, "myfile.bin", -1, SQLITE_STATIC);
    sqlite3_bind_blob(stmt, 2, data, size, SQLITE_STATIC);

    int rc = sqlite3_step(stmt);
    sqlite3_finalize(stmt);

    return rc;
}

int read_blob(sqlite3 *db, int rowid, void *buffer, int size) {
    sqlite3_blob *blob;
    int rc;

    // Open blob for incremental I/O
    rc = sqlite3_blob_open(db, "main", "files", "data", rowid, 0, &blob);
    if (rc != SQLITE_OK) {
        fprintf(stderr, "Cannot open blob: %s\n", sqlite3_errmsg(db));
        return rc;
    }

    int blob_size = sqlite3_blob_bytes(blob);
    printf("Blob size: %d bytes\n", blob_size);

    // Read blob data
    rc = sqlite3_blob_read(blob, buffer, size < blob_size ? size : blob_size, 0);

    sqlite3_blob_close(blob);
    return rc;
}

// Incremental blob writing
int write_blob_incremental(sqlite3 *db, int rowid, const void *data, int size) {
    sqlite3_blob *blob;
    int rc;

    // Open blob for writing (1 = write mode)
    rc = sqlite3_blob_open(db, "main", "files", "data", rowid, 1, &blob);
    if (rc != SQLITE_OK) {
        return rc;
    }

    // Write data in chunks
    const int chunk_size = 4096;
    for (int offset = 0; offset < size; offset += chunk_size) {
        int bytes_to_write = (size - offset) < chunk_size ? (size - offset) : chunk_size;
        rc = sqlite3_blob_write(blob, (char *)data + offset, bytes_to_write, offset);
        if (rc != SQLITE_OK) {
            break;
        }
    }

    sqlite3_blob_close(blob);
    return rc;
}
```

## Command-Line Shell (sqlite3)

### Interactive Shell Usage

The sqlite3 command-line program provides an interactive interface for database
manipulation, scripting, and administration tasks.

```bash
# Open database
sqlite3 mydb.db

# Open in-memory database
sqlite3 :memory:

# Execute SQL and exit
sqlite3 mydb.db "SELECT * FROM users;"

# Read SQL from file
sqlite3 mydb.db < schema.sql

# Execute multiple commands
sqlite3 mydb.db <<EOF
CREATE TABLE test (id INTEGER, name TEXT);
INSERT INTO test VALUES (1, 'Alice'), (2, 'Bob');
SELECT * FROM test;
EOF
```

### Shell Commands and Configuration

The shell provides dot commands for configuration, import/export, and database
inspection.

```sql
-- Display settings
.show

-- Set output mode
.mode column
.mode csv
.mode json
.mode table
.mode box
.mode markdown

-- Headers and formatting
.headers on
.width 10 20 30
.separator '|'

-- Database schema inspection
.tables
.tables 'user%'
.schema users
.schema
.indexes users
.fullschema

-- Import/export data
.mode csv
.import data.csv users
.headers on
.output users.csv
SELECT * FROM users;
.output stdout

-- Backup and restore
.backup mydb_backup.db
.restore mydb_backup.db

-- Execute SQL from file
.read schema.sql

-- Timing queries
.timer on
SELECT COUNT(*) FROM users;

-- Explain query plan
.eqp on
SELECT * FROM users WHERE age > 25;

-- Save output to file
.once output.txt
SELECT * FROM users;

-- Database integrity check
PRAGMA integrity_check;
PRAGMA quick_check;

-- Optimize database
PRAGMA optimize;
VACUUM;
```

### CSV and Data Import

Efficient bulk data loading from CSV files with proper schema handling and error
checking.

```bash
# Create table for CSV import
sqlite3 mydb.db <<EOF
CREATE TABLE users (
    id INTEGER PRIMARY KEY,
    name TEXT NOT NULL,
    email TEXT,
    age INTEGER
);
EOF

# Import CSV with headers
sqlite3 mydb.db <<EOF
.mode csv
.import --csv users.csv users
EOF

# Import without headers (skip first line)
sqlite3 mydb.db <<EOF
.mode csv
.import --csv --skip 1 users.csv users
EOF

# Export to CSV
sqlite3 mydb.db <<EOF
.headers on
.mode csv
.output users_export.csv
SELECT * FROM users;
.output stdout
EOF

# Export to JSON
sqlite3 mydb.db <<EOF
.mode json
.output users.json
SELECT * FROM users;
.output stdout
EOF

# Bulk operations with transaction
sqlite3 mydb.db <<EOF
BEGIN TRANSACTION;
.mode csv
.import large_data.csv staging_table
INSERT INTO users SELECT * FROM staging_table WHERE age >= 18;
DROP TABLE staging_table;
COMMIT;
EOF
```

## R-Tree Spatial Index Extension

### R-Tree Virtual Table

R-Tree indexes enable efficient multi-dimensional range queries for geospatial,
CAD, and scientific applications.

```sql
-- Create R-Tree index for 2D points
CREATE VIRTUAL TABLE locations_idx USING rtree(
    id,              -- Integer primary key
    min_x, max_x,    -- X-axis bounds
    min_y, max_y     -- Y-axis bounds
);

-- Create R-Tree for rectangles
CREATE VIRTUAL TABLE buildings USING rtree(
    building_id,
    min_x, max_x,
    min_y, max_y
);

-- Insert point data (for points, min equals max)
INSERT INTO locations_idx VALUES (1, -73.9857, -73.9857, 40.7484, 40.7484);  -- Empire State Building
INSERT INTO locations_idx VALUES (2, -73.9851, -73.9851, 40.7580, 40.7580);  -- Times Square

-- Insert rectangle data
INSERT INTO buildings VALUES (1, 10.0, 20.0, 10.0, 20.0);
INSERT INTO buildings VALUES (2, 15.0, 25.0, 15.0, 25.0);

-- Range query: find points within bounds
SELECT id FROM locations_idx
WHERE min_x >= -74.0 AND max_x <= -73.9
  AND min_y >= 40.7 AND max_y <= 40.8;

-- Find overlapping rectangles
SELECT building_id FROM buildings
WHERE max_x >= 12.0 AND min_x <= 18.0
  AND max_y >= 12.0 AND min_y <= 18.0;

-- Find buildings containing a point
SELECT building_id FROM buildings
WHERE min_x <= 17.5 AND max_x >= 17.5
  AND min_y <= 17.5 AND max_y >= 17.5;

-- Nearest neighbor search (SQLite 3.24.0+)
SELECT id,
       (max_x - (-73.9857)) * (max_x - (-73.9857)) +
       (max_y - 40.7484) * (max_y - 40.7484) AS distance_squared
FROM locations_idx
WHERE min_x >= -74.1 AND max_x <= -73.8
  AND min_y >= 40.6 AND max_y <= 40.9
ORDER BY distance_squared
LIMIT 10;
```

## Virtual Tables and Extensions

### Creating Custom Virtual Tables

Virtual tables allow SQLite to query external data sources or implement custom
table behaviors in C.

```c
#include <sqlite3ext.h>
SQLITE_EXTENSION_INIT1

// Simple virtual table implementation
typedef struct simple_vtab {
    sqlite3_vtab base;
    // Custom fields
} simple_vtab;

typedef struct simple_cursor {
    sqlite3_vtab_cursor base;
    int row_id;
} simple_cursor;

static int simpleConnect(
    sqlite3 *db,
    void *pAux,
    int argc, const char *const*argv,
    sqlite3_vtab **ppVtab,
    char **pzErr
) {
    simple_vtab *pNew;
    int rc;

    rc = sqlite3_declare_vtab(db,
        "CREATE TABLE x(id INTEGER, name TEXT, value REAL)"
    );

    if (rc == SQLITE_OK) {
        pNew = sqlite3_malloc(sizeof(*pNew));
        *ppVtab = (sqlite3_vtab*)pNew;
        if (pNew == 0) return SQLITE_NOMEM;
        memset(pNew, 0, sizeof(*pNew));
    }

    return rc;
}

static int simpleDisconnect(sqlite3_vtab *pVtab) {
    simple_vtab *p = (simple_vtab*)pVtab;
    sqlite3_free(p);
    return SQLITE_OK;
}

static int simpleOpen(sqlite3_vtab *p, sqlite3_vtab_cursor **ppCursor) {
    simple_cursor *pCur;
    pCur = sqlite3_malloc(sizeof(*pCur));
    if (pCur == 0) return SQLITE_NOMEM;
    memset(pCur, 0, sizeof(*pCur));
    *ppCursor = &pCur->base;
    return SQLITE_OK;
}

static int simpleClose(sqlite3_vtab_cursor *cur) {
    simple_cursor *pCur = (simple_cursor*)cur;
    sqlite3_free(pCur);
    return SQLITE_OK;
}

static sqlite3_module simpleModule = {
    0,                    // iVersion
    simpleConnect,        // xCreate
    simpleConnect,        // xConnect
    NULL,                 // xBestIndex
    simpleDisconnect,     // xDisconnect
    simpleDisconnect,     // xDestroy
    simpleOpen,           // xOpen
    simpleClose,          // xClose
    NULL,                 // xFilter
    NULL,                 // xNext
    NULL,                 // xEof
    NULL,                 // xColumn
    NULL,                 // xRowid
    NULL,                 // xUpdate
    NULL,                 // xBegin
    NULL,                 // xSync
    NULL,                 // xCommit
    NULL,                 // xRollback
    NULL,                 // xFindFunction
    NULL,                 // xRename
};

#ifdef _WIN32
__declspec(dllexport)
#endif
int sqlite3_simple_init(
    sqlite3 *db,
    char **pzErrMsg,
    const sqlite3_api_routines *pApi
) {
    SQLITE_EXTENSION_INIT2(pApi);
    return sqlite3_create_module(db, "simple", &simpleModule, 0);
}
```

### Loading and Using Extensions

SQLite extensions add functionality like custom functions, collations, and
virtual tables dynamically at runtime.

```sql
-- Enable extension loading
.load './spellfix1'
.load './csv'

-- Use CSV virtual table
CREATE VIRTUAL TABLE temp.csvtable USING csv(
    filename='data.csv',
    header=yes
);

SELECT * FROM csvtable WHERE column1 = 'value';

-- Load custom extension
SELECT load_extension('./myextension.so');

-- Use custom functions from extension
SELECT my_custom_function(column) FROM table;
```

```c
// Custom SQL function implementation
#include <sqlite3ext.h>
SQLITE_EXTENSION_INIT1

static void reverse_string(
    sqlite3_context *context,
    int argc,
    sqlite3_value **argv
) {
    const char *text;
    char *result;
    int len, i;

    if (argc != 1) {
        sqlite3_result_error(context, "reverse() requires exactly 1 argument", -1);
        return;
    }

    text = (const char *)sqlite3_value_text(argv[0]);
    if (text == NULL) {
        sqlite3_result_null(context);
        return;
    }

    len = strlen(text);
    result = sqlite3_malloc(len + 1);
    if (result == NULL) {
        sqlite3_result_error_nomem(context);
        return;
    }

    for (i = 0; i < len; i++) {
        result[i] = text[len - 1 - i];
    }
    result[len] = '\0';

    sqlite3_result_text(context, result, len, sqlite3_free);
}

#ifdef _WIN32
__declspec(dllexport)
#endif
int sqlite3_extension_init(
    sqlite3 *db,
    char **pzErrMsg,
    const sqlite3_api_routines *pApi
) {
    SQLITE_EXTENSION_INIT2(pApi);
    return sqlite3_create_function(
        db,
        "reverse",           // Function name
        1,                   // Number of arguments
        SQLITE_UTF8,         // Text encoding
        NULL,                // User data
        reverse_string,      // Implementation
        NULL,                // Step function (for aggregates)
        NULL                 // Final function (for aggregates)
    );
}
```

## Backup and Recovery

### Online Backup API

The backup API allows copying database contents while the database is in use,
enabling hot backups without downtime.

```c
#include <sqlite3.h>
#include <stdio.h>

int backup_database(sqlite3 *pSource, const char *zDestFile) {
    sqlite3 *pDest;
    sqlite3_backup *pBackup;
    int rc;

    // Open destination database
    rc = sqlite3_open(zDestFile, &pDest);
    if (rc != SQLITE_OK) {
        fprintf(stderr, "Cannot open destination database: %s\n", sqlite3_errmsg(pDest));
        sqlite3_close(pDest);
        return rc;
    }

    // Initialize backup
    pBackup = sqlite3_backup_init(pDest, "main", pSource, "main");
    if (pBackup == NULL) {
        fprintf(stderr, "Cannot initialize backup: %s\n", sqlite3_errmsg(pDest));
        sqlite3_close(pDest);
        return SQLITE_ERROR;
    }

    // Perform backup with progress monitoring
    do {
        rc = sqlite3_backup_step(pBackup, 100);  // Copy 100 pages at a time

        int remaining = sqlite3_backup_remaining(pBackup);
        int total = sqlite3_backup_pagecount(pBackup);
        printf("Backup progress: %d/%d pages\r", total - remaining, total);
        fflush(stdout);

        if (rc == SQLITE_OK || rc == SQLITE_BUSY || rc == SQLITE_LOCKED) {
            sqlite3_sleep(100);  // Sleep 100ms before retry
        }
    } while (rc == SQLITE_OK || rc == SQLITE_BUSY || rc == SQLITE_LOCKED);

    printf("\n");

    // Finalize backup
    sqlite3_backup_finish(pBackup);

    if (rc == SQLITE_DONE) {
        rc = SQLITE_OK;
        printf("Backup completed successfully\n");
    } else {
        fprintf(stderr, "Backup failed: %s\n", sqlite3_errmsg(pDest));
    }

    sqlite3_close(pDest);
    return rc;
}

// Backup to in-memory database
int backup_to_memory(sqlite3 *pFile, sqlite3 **ppMemory) {
    int rc;
    sqlite3_backup *pBackup;

    rc = sqlite3_open(":memory:", ppMemory);
    if (rc != SQLITE_OK) return rc;

    pBackup = sqlite3_backup_init(*ppMemory, "main", pFile, "main");
    if (pBackup == NULL) {
        sqlite3_close(*ppMemory);
        return SQLITE_ERROR;
    }

    rc = sqlite3_backup_step(pBackup, -1);  // Copy entire database
    sqlite3_backup_finish(pBackup);

    return rc == SQLITE_DONE ? SQLITE_OK : rc;
}
```

## Write-Ahead Logging (WAL) Mode

### Enabling and Configuring WAL

WAL mode provides better concurrency and performance by allowing readers and
writers to operate simultaneously.

```sql
-- Enable WAL mode
PRAGMA journal_mode = WAL;

-- Configure WAL parameters
PRAGMA wal_autocheckpoint = 1000;  -- Checkpoint after 1000 pages
PRAGMA wal_checkpoint(TRUNCATE);   -- Truncate WAL file

-- Check WAL status
PRAGMA journal_mode;

-- Disable WAL (switch back to DELETE mode)
PRAGMA journal_mode = DELETE;
```

```c
#include <sqlite3.h>

int configure_wal(sqlite3 *db) {
    char *err_msg = NULL;
    int rc;

    // Enable WAL mode
    rc = sqlite3_exec(db, "PRAGMA journal_mode=WAL", NULL, NULL, &err_msg);
    if (rc != SQLITE_OK) {
        fprintf(stderr, "Cannot enable WAL: %s\n", err_msg);
        sqlite3_free(err_msg);
        return rc;
    }

    // Set autocheckpoint interval
    rc = sqlite3_wal_autocheckpoint(db, 1000);
    if (rc != SQLITE_OK) {
        fprintf(stderr, "Cannot set autocheckpoint: %s\n", sqlite3_errmsg(db));
        return rc;
    }

    // Manual checkpoint
    int nLog, nCkpt;
    rc = sqlite3_wal_checkpoint_v2(
        db,
        NULL,                          // Database name (NULL = all)
        SQLITE_CHECKPOINT_FULL,        // Checkpoint mode
        &nLog,                         // Output: WAL size
        &nCkpt                         // Output: Checkpointed frames
    );

    printf("WAL checkpoint: %d frames in WAL, %d checkpointed\n", nLog, nCkpt);

    return rc;
}
```

## Summary and Integration Patterns

This documentation provides comprehensive coverage of SQLite's capabilities,
from basic SQL operations to advanced features like full-text search, spatial
indexing, and custom extensions. SQLite excels as an embedded database for
applications requiring zero-configuration, ACID compliance, and cross-platform
compatibility. Its serverless architecture eliminates network overhead and
simplifies deployment, making it ideal for mobile apps, desktop software, IoT
devices, and as an application file format replacement for XML/JSON.

Integration patterns typically involve opening a database connection,
configuring pragmas for optimal performance (WAL mode, cache size, foreign
keys), preparing and executing SQL statements with parameter binding for
security, and properly managing transactions for data integrity. For web
applications, SQLite serves well as a read-heavy database with occasional
writes, while the C API enables tight integration in native applications.
Extensions and virtual tables provide powerful customization options, allowing
developers to add domain-specific functionality while maintaining SQL query
compatibility. The comprehensive documentation, battle-tested reliability, and
public domain license make SQLite a versatile choice for projects ranging from
simple data storage to complex analytical workloads.
