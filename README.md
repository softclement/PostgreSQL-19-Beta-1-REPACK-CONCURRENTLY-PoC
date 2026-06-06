# PostgreSQL 19 Beta 1 – REPACK (CONCURRENTLY) PoC

## Overview

PostgreSQL 19 introduces a built-in `REPACK` command with `CONCURRENTLY` support, providing an online method to reclaim table bloat without requiring third-party tools such as `pg_repack`.

This Proof of Concept (PoC) demonstrates:

* Creating a large table with 20 million rows
* Generating table bloat
* Comparing VACUUM and REPACK behavior
* Running REPACK concurrently with active workloads
* Measuring storage savings
* Verifying that reads and writes continue during the operation

---

## Environment

| Component  | Version             |
| ---------- | ------------------- |
| OS         | Ubuntu 24.04 (WSL2) |
| PostgreSQL | 19 Beta 1           |
| Database   | pocdb               |

---

## Test Scenario

### Step 1: Create Test Table

```sql
DROP TABLE IF EXISTS sales;

CREATE TABLE sales (
    id BIGSERIAL PRIMARY KEY,
    customer_id INT,
    amount NUMERIC(10,2),
    created_at TIMESTAMP
);
```

---

### Step 2: Load 20 Million Rows

```sql
INSERT INTO sales(customer_id, amount, created_at)
SELECT
    gs % 100000,
    round((random()*1000)::numeric,2),
    now()
FROM generate_series(1,20000000) gs;
```

---

### Step 3: Gather Statistics

```sql
ANALYZE sales;
```

---

### Step 4: Capture Initial Size

```sql
SELECT
    pg_size_pretty(pg_relation_size('sales'))       AS table_size,
    pg_size_pretty(pg_indexes_size('sales'))        AS index_size,
    pg_size_pretty(pg_total_relation_size('sales')) AS total_size;
```

Initial Result:

| Table Size | Index Size | Total Size |
| ---------- | ---------- | ---------- |
| 1149 MB    | 428 MB     | 1578 MB    |

---

### Step 5: Create Table Bloat

Delete approximately 80% of rows.

```sql
DELETE
FROM sales
WHERE id <= 16000000;
```

Rows deleted:

```text
16,000,000
```

Remaining rows:

```text
4,000,000
```

---

### Step 6: Verify Size Before VACUUM

```sql
SELECT
    pg_size_pretty(pg_relation_size('sales'))       AS table_size,
    pg_size_pretty(pg_indexes_size('sales'))        AS index_size,
    pg_size_pretty(pg_total_relation_size('sales')) AS total_size;
```

Result:

| Table Size | Index Size | Total Size |
| ---------- | ---------- | ---------- |
| 1149 MB    | 428 MB     | 1578 MB    |

Despite deleting 16 million rows, the physical table size remained unchanged.

---

### Step 7: Run VACUUM ANALYZE

```sql
VACUUM ANALYZE sales;
```

Check size again:

```sql
SELECT
    pg_size_pretty(pg_relation_size('sales'))       AS table_size,
    pg_size_pretty(pg_indexes_size('sales'))        AS index_size,
    pg_size_pretty(pg_total_relation_size('sales')) AS total_size;
```

Result:

| Table Size | Index Size | Total Size |
| ---------- | ---------- | ---------- |
| 1149 MB    | 428 MB     | 1578 MB    |

Observation:

VACUUM removed dead tuples but did not reclaim disk space.

---

## REPACK (CONCURRENTLY) Test

### Terminal 1 – Start REPACK

```sql
REPACK (CONCURRENTLY) sales;
```

Result:

```text
REPACK
```

---

### Terminal 2 – Concurrent Inserts

While REPACK was running:

```sql
DO $$
DECLARE
    i int;
BEGIN
    FOR i IN 1..100 LOOP
        INSERT INTO sales(customer_id, amount, created_at)
        SELECT
            gs % 100000,
            round((random()*1000)::numeric,2),
            now()
        FROM generate_series(1,10000) gs;

        COMMIT;
    END LOOP;
END $$;
```

Rows inserted during REPACK:

```text
1,000,000
```

---

### Terminal 3 – Concurrent Reads

```sql
SELECT
    customer_id,
    count(*) AS rows,
    sum(amount) AS total_amount
FROM sales
GROUP BY customer_id
ORDER BY total_amount DESC
LIMIT 10;
```

Result:

```text
Query completed successfully during REPACK.
```

This confirms that read operations remained available.

---

### Terminal 4 – Lock Monitoring

```sql
SELECT
    a.pid,
    a.state,
    l.mode,
    l.granted
FROM pg_stat_activity a
JOIN pg_locks l
     ON a.pid = l.pid
WHERE a.datname = current_database()
ORDER BY pid;
```

Observation:

```text
No long-running ACCESS EXCLUSIVE lock observed.
```

---

### Terminal 5 – Replication Slot Monitoring

```sql
SELECT
    slot_name,
    slot_type,
    active,
    restart_lsn
FROM pg_replication_slots;
```

Observation:

```text
No active slot visible at capture time.
```

The operation completed quickly enough that any temporary slot was likely removed before inspection.

---

## Final Size After REPACK

```sql
SELECT
    pg_size_pretty(pg_relation_size('sales'))       AS table_size,
    pg_size_pretty(pg_indexes_size('sales'))        AS index_size,
    pg_size_pretty(pg_total_relation_size('sales')) AS total_size;
```

Result:

| Table Size | Index Size | Total Size |
| ---------- | ---------- | ---------- |
| 287 MB     | 107 MB     | 394 MB     |

---

## Storage Savings

| Metric     | Before REPACK | After REPACK |
| ---------- | ------------- | ------------ |
| Table Size | 1149 MB       | 287 MB       |
| Index Size | 428 MB        | 107 MB       |
| Total Size | 1578 MB       | 394 MB       |

Space Reclaimed:

```text
1578 MB - 394 MB = 1184 MB
```

Approximately:

```text
1.16 GB reclaimed
```

Reduction:

```text
75% storage reduction
```

---

## Key Findings

### VACUUM ANALYZE

* Removes dead tuples
* Updates statistics
* Does not shrink table files

### REPACK (CONCURRENTLY)

* Reclaims unused space
* Rebuilds indexes
* Minimizes locking
* Allows concurrent reads
* Allows concurrent writes
* Built directly into PostgreSQL 19

---

## Comparison

| Feature             | VACUUM ANALYZE | VACUUM FULL | REPACK (CONCURRENTLY) |
| ------------------- | -------------- | ----------- | --------------------- |
| Removes Dead Tuples | Yes            | Yes         | Yes                   |
| Reclaims Disk Space | No             | Yes         | Yes                   |
| Rebuilds Table      | No             | Yes         | Yes                   |
| Online Operation    | Yes            | No          | Yes                   |
| Allows Reads        | Yes            | No          | Yes                   |
| Allows Writes       | Yes            | No          | Yes                   |
| Built-in            | Yes            | Yes         | Yes (PostgreSQL 19)   |

---

## Conclusion

PostgreSQL 19's built-in `REPACK (CONCURRENTLY)` provides DBAs with an online table compaction mechanism that significantly reduces storage consumption while keeping applications available.

In this PoC:

* Loaded 20 million rows
* Deleted 16 million rows
* Verified VACUUM did not reduce storage
* Executed REPACK concurrently
* Continued INSERT and SELECT workloads during the operation
* Reduced total storage from 1578 MB to 394 MB
* Reclaimed approximately 1.16 GB of disk space

This feature represents a significant improvement for PostgreSQL administrators managing large, heavily updated tables.
