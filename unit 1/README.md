DBS101 — Unit 1: Introduction to Database Systems
Simple Study Notes
---
1. Basic Concepts
Data = raw facts and figures (e.g. student name, age, marks).
When data is organized, it becomes information.
Database = a structured collection of related data, stored electronically for easy access.
DBMS (Database Management System) = software used to store, manage and access the database (e.g. a student registration system).
Why we need databases:
Reduce data duplication
Ensure consistency
Allow many users to access data at once
Provide security and backup
---
2. View of Data (3 Levels of Abstraction)
Databases hide complexity from users using three levels:
Level	Description	Who uses it
Physical Level	Lowest level — how data is actually stored on disk (files, indexes, formats)	System / storage
Logical Level	What data is stored and the relationships between data	Designers / DBAs
View Level	Highest level — shows only part of the database to a user, hides the rest	End users
Example: A lecturer sees only student grades, not personal details.
These levels provide data independence and security.
---
3. Purpose of Database Systems
Databases were created to fix the problems of old file-processing systems:
Reduce data redundancy — central storage instead of duplicate files
Data consistency — updates reflected everywhere
Data sharing — many users access the same data
Data integrity — rules ensure valid data
Data security — access control
Backup and recovery — recover data after failures
---
4. History of Database Systems
Era	Model	Notes / Example
1950s–60s	File Systems	Each app had its own files → redundancy
1960s	Hierarchical	Tree structure, one parent per record (IBM IMS)
1970s	Network	Records can have multiple parents (CODASYL)
1970s–Present	Relational	Data in tables; by E. F. Codd; uses SQL
Modern types: Object-oriented, NoSQL, Distributed, and Cloud databases.
---
5. Where Databases Are Used
Banking, Airline reservations, Universities, E-commerce / online shopping, Healthcare, Telecommunications billing, Social media, and Government records.
---
6. Database Languages
Language	Full Form	Purpose	Examples
DDL	Data Definition Language	Define structure	CREATE, ALTER, DROP
DML	Data Manipulation Language	Work with data	INSERT, UPDATE, DELETE, SELECT
DCL	Data Control Language	Control access	GRANT, REVOKE
TCL	Transaction Control Language	Manage transactions	COMMIT, ROLLBACK
The most widely used database language is SQL (Structured Query Language).
---
7. Database Design
Three stages:
Conceptual Design — create ER models (entities & relationships), e.g. Student, Course, Enrollment.
Logical Design — convert the model into relational tables.
Physical Design — decide how data is stored (indexing, storage structures, access methods).
Good design ensures data integrity, efficient queries, and minimal redundancy.
---
8. Database Engine
The core part of a DBMS. Its functions:
Data storage — handles how data is stored on disk
Query processing — processes and retrieves data
Transaction management — ensures ACID properties
Concurrency control — lets many users work without conflict
Examples: InnoDB (MySQL), PostgreSQL Engine, Oracle Database Engine.
---
9. ACID Properties (Reliable Transactions)
Property	Meaning	Simple Idea
Atomicity	All steps happen, or none	"All or nothing"
Consistency	DB moves from one valid state to another	Rules are never broken
Isolation	Transactions don't interfere	They behave as if running alone
Durability	Committed data stays saved	Survives crashes/power failure
Bank transfer example:
Atomicity: deduct from A and add to B — or neither happens.
Consistency: a balance can't go negative, so an over-withdrawal is rejected.
Isolation: two students booking the last seat → only one succeeds.
Durability: once confirmed, the transfer is saved permanently in logs.
---
10. Database Architectures
Architecture	Setup	Example
1-Tier	App + database on the same computer	MS Access on a PC
2-Tier	Client connects directly to a database server	Client app ↔ SQL Server
3-Tier	Presentation → Application → Database layer	Web Browser → Web Server → Database
3-Tier is most common in web apps. Benefits: scalability, security, better performance.
---
11. Database Users and Administrators
Database Administrator (DBA) — manages the database: security, backup/recovery, performance tuning, user management.
Application Programmers — build applications that use the database (Java, Python).
Sophisticated Users — write complex SQL queries directly.
Specialized Users — build special apps (CAD, AI systems).
End Users — everyday people using the apps (bank customers, students).
---
Quick Quiz Answers (from slides)
Three levels of abstraction: Physical, Logical, View.
DBMS stands for: Database Management System.
One database language: SQL (or DDL / DML / DCL / TCL).
---
Key Takeaways
Databases organize and manage large amounts of data.
A DBMS provides security, consistency, and efficiency.
Databases are used in almost every modern application.
---
Reference: Silberschatz, Korth & Sudarshan, Database System Concepts (7th ed.); Elmasri & Navathe, Fundamentals of Database Systems (7th ed.).