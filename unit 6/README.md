# DBS101 — Unit VI: Indexing and Query Processing (Simple Notes)

## 1. Basic Concepts of Indexing
**Indexing** = a separate structure storing key values + pointers to records, used to speed up data retrieval.
- Without an index → linear search (scan every row).
- With an index → directly locate the data.

**Why needed:** reduces search time, minimizes disk I/O, improves SELECT performance.

An index stores two things: a **search key** and a **pointer** to the actual data.

## 2. Indexing Structures
### Single-Level Index
A simple list of keys with pointers (e.g. `10 → Block1`). Not efficient for large databases.

### Multi-Level Index
An index built on top of another index — greatly reduces search space.

### B-Tree
A self-balancing tree where nodes are sorted (lowest left, highest right) and a node can have more than two children.
- Height ≈ log_M N (M = order, N = nodes); adjusts automatically on updates.
- All leaf nodes are at the **same level**; height is kept as low as possible.
- Data pointers exist at **both internal and leaf nodes**.

### B+ Tree (most important)
- **Internal nodes** store keys only.
- **Leaf nodes** store all key values + data pointers.
- All leaves at the same level (balanced) and **linked together** for ordered/sequential access.

**Advantages:** fast search O(log n), supports range queries, efficient disk access.
👉 Most DBMS (MySQL, Oracle, PostgreSQL) use **B+ Tree indexing**.

### B-Tree vs B+ Tree
| Basis | B-Tree | B+ Tree |
|-------|--------|---------|
| Data pointers | In all nodes | Only in leaf nodes |
| Search | Slower (keys spread out) | Faster (all keys at leaves) |
| Duplicate keys | Not maintained | Maintained (keys repeated in leaves) |
| Insertion/Deletion | More complex | Easier, predictable |
| Leaf linkage | Not linked | Linked (like a linked list) |
| Sequential access | Not possible | Possible |
| Height | Larger | Smaller for same node count |

## 3. Ordered vs Unordered Indices
- **Ordered index** – records sorted by key. Fast search & efficient range queries, but slower inserts (must maintain order).
- **Unordered index (heap file)** – records stored randomly. Fast insertion, but slow search and inefficient range queries.

| Feature | Ordered | Unordered |
|---------|---------|-----------|
| Search speed | Fast | Slow |
| Insert speed | Slower | Fast |
| Range query | Efficient | Inefficient |

## 4. Indexing Temporal & Spatial Data
- **Temporal indexing** = time-based access (e.g. salary history, patient records) → supports historical/time-based queries.
- **Spatial indexing** = location/geometry-based access (e.g. maps, GPS) → uses specialized structures like **R-trees** and **Quad-trees**.

## 5. Indexing for Search
Searches supported by indexes:
1. **Exact match** – `Name = 'Sonam'`
2. **Range query** – `Age > 20`
3. **Pattern matching** – `Name LIKE 'S%'`

**Performance:** without index O(n); with index O(log n).
⚠️ Too many indexes slow down INSERT, UPDATE, and DELETE.

## 6. Query Processing and Optimization
**Query processing** converts an SQL query into an efficient execution plan and retrieves the result. The DBMS does not run SQL directly — it goes through several steps:

```
SQL Query → Parsing → Translation (Relational Algebra) → Optimization → Execution
```

1. **SQL Query** – what the user writes.
2. **Parsing** – checks syntax, that tables/columns exist, and the condition is valid.
3. **Translation** – converts SQL into relational algebra (e.g. PROJECT name, age over SELECT age > 20 over Student).
4. **Optimization** – picks the cheapest/fastest plan (e.g. full scan vs using an index on `age`), reducing disk access, CPU, memory, and time.
5. **Execution** – runs the chosen plan and returns the result.

### Measures of Query Cost
Cost is mainly measured by **Disk I/O operations** (most important), plus CPU time and memory usage.
👉 Minimizing disk access = faster query.

### Evaluation of Expressions
A simple query executes as: **Table Scan → Filter Condition → Result**.
A join (`A JOIN B ON A.id = B.id`) reads both tables and matches rows on the condition.

### Choice of Evaluation Plans
The same query can run via different **join strategies**:
1. **Nested Loop Join** – compare each row of A with each row of B.
2. **Hash Join** – build a hash table for faster matching.
3. **Sort-Merge Join** – sort both tables, then merge.

The **query optimizer** automatically selects the plan with the lowest cost / fastest execution.

## Final Summary
- Indexing improves data retrieval speed.
- **B+ Tree** is the most important indexing structure.
- Ordered indexes support efficient search and range queries.
- Query processing converts SQL into execution steps.
- Query optimization selects the best execution plan.

*Reference: Elmasri & Navathe, Fundamentals of Database Systems (7th ed.); GeeksforGeeks, "Difference between B-tree and B+ tree."*
