# KinlayGyeltshen_02240347_DBS101# DBS101 
Unit III: Introduction to SQL (Simple Notes)

## 1. What is SQL?
SQL (Structured Query Language) is the standard language to work with relational databases (data stored in tables of rows and columns). Used to create tables, insert, retrieve, update, and delete data.

**Command types:**
- **DDL** (Data Definition) → CREATE, ALTER, DROP
- **DML** (Data Manipulation) → INSERT, UPDATE, DELETE
- **DQL** (Data Query) → SELECT
- **DCL** (Data Control) → GRANT

## 2. Data Definition (DDL)
```sql
CREATE TABLE Student (
  StudentID INT PRIMARY KEY,
  Name VARCHAR(50),
  Age INT
);

ALTER TABLE Student ADD Email VARCHAR(100);   -- add column
DROP TABLE Student;                            -- delete table
```
**Constraints:** PRIMARY KEY (unique + not null), FOREIGN KEY (links tables), NOT NULL, UNIQUE.

## 3. Basic SELECT Queries
```sql
SELECT * FROM Student;                          -- all columns
SELECT Name FROM Student WHERE Age > 18;        -- with condition
SELECT Name FROM Student ORDER BY Age DESC;     -- sort
SELECT Age, COUNT(*) FROM Student GROUP BY Age; -- group
```
Clauses: SELECT (columns) → FROM (table) → WHERE (filter rows) → GROUP BY → HAVING → ORDER BY.

## 4. Additional Operators
- **AND / OR / NOT** – combine conditions
- **LIKE** – pattern match (`'A%'` = starts with A)
- **BETWEEN** – range (`Age BETWEEN 18 AND 25`)
- **IN** – membership (`Age IN (18, 20, 22)`)

## 5. Set Operations
Both queries must return the same number of columns with compatible types.
- **UNION** – combines, removes duplicates
- **UNION ALL** – combines, keeps duplicates (faster)
- **INTERSECT** – rows in BOTH queries
- **EXCEPT** – rows in first query but NOT in second

```sql
SELECT Name FROM Student UNION     SELECT Name FROM Teacher;
SELECT Name FROM Student INTERSECT SELECT Name FROM Alumni;
SELECT Name FROM Student EXCEPT    SELECT Name FROM Alumni;
```

## 6. NULL Values
NULL = missing/unknown. It is NOT zero, blank, or empty string.
Use `IS NULL` / `IS NOT NULL` — never `=` or `!=`.
```sql
SELECT * FROM Student WHERE Age IS NULL;
SELECT * FROM Student WHERE Age IS NOT NULL;
```
- `Age = NULL` is **wrong**; `Age IS NULL` is **correct**.
- Aggregate functions (AVG, SUM, COUNT(column)) usually ignore NULLs.

## 7. Aggregate Functions
- **COUNT()** – count rows
- **SUM()** – total
- **AVG()** – average
- **MAX() / MIN()** – highest / lowest

```sql
SELECT COUNT(*) FROM Student;
SELECT AVG(Age) FROM Student;
SELECT Age, COUNT(*) FROM Student GROUP BY Age HAVING COUNT(*) > 2;
```
**WHERE vs HAVING:** WHERE filters rows *before* grouping; HAVING filters groups *after* grouping.

## 8. Nested Subqueries
A query inside another query (inner query result used by outer query).
- **Single-row** – returns one value
- **Multiple-row** – returns many values (use with IN)
- **Correlated** – inner query depends on each outer row

```sql
-- compare with average
SELECT Name FROM Student WHERE Age > (SELECT AVG(Age) FROM Student);

-- membership
SELECT Name FROM Student WHERE StudentID IN (SELECT StudentID FROM Course);

-- correlated (compare each student to their own average)
SELECT StudentID, Subject, Marks FROM Exam E
WHERE Marks > (SELECT AVG(Marks) FROM Exam WHERE StudentID = E.StudentID);
```

## 9. Modifying Data (DML)
```sql
INSERT INTO Student (StudentID, Name, Age) VALUES (1, 'John', 20);
UPDATE Student SET Age = 21 WHERE StudentID = 1;
DELETE FROM Student WHERE StudentID = 3;
```
⚠️ Always use WHERE in UPDATE/DELETE — without it, ALL rows are affected.

## Quick Recap
SQL manages relational databases: DDL defines structure, SELECT retrieves data, WHERE filters, GROUP BY/HAVING summarize, subqueries handle complex logic, and INSERT/UPDATE/DELETE modify data. Good queries are correct, clear, efficient, and safe.

*Reference: Elmasri & Navathe, Fundamentals of Database Systems (7th ed.); Halvorsen, Introduction to Database Systems.*
