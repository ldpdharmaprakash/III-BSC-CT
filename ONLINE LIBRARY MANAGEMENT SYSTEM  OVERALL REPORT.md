# ONLINE LIBRARY MANAGEMENT SYSTEM
 
### A Project Report on Database Design, SQL and PL/SQL Programming using Oracle
 
**Skill Subject** RDBMS and Oracle PL/SQL
 
Submitted by: **[DHARMAPRAKASH L]** 
 **[Computer Science Mentor ]**, **[Bharathidasan college of arts and science ]**
Academic Year: **[2025 – 2026]**
 
---
 
## DECLARATION
 
I, **[Student Name]**, hereby declare that this project report titled **"Online Library Management System"** is a record of original work carried out by me under the guidance of **[Guide Name]**, Department of **[Department Name]**, **[College Name]**. This work has not been submitted, in part or in full, to any other university or institution for the award of any degree or diploma.
 
Place: **[Place]**
Date: **[Date]**
 
Signature of the Student
 
---
 
## ABSTRACT
 
Libraries handle large volumes of information about books, members, issue and return transactions and fines. When these records are maintained manually, problems such as duplicate member records, incorrect fine calculation, difficulty in tracking overdue books and the lack of access control arise.
 
The **Online Library Management System** is a relational database application developed using **Oracle SQL and PL/SQL** that digitizes the operations of a college library. The database stores information about members, user accounts and roles, books, categories, authors, publishers, book issues, book returns and fines. The design follows the Entity-Relationship model and is normalized up to Third Normal Form (3NF), resulting in eleven related tables with primary keys, foreign keys and integrity constraints.
 
Business rules are implemented inside the database using stored procedures, functions, packages and triggers. These automatically check book availability, record issue and return transactions, update stock and calculate fines for late returns. Database security is achieved through Oracle users, roles and privileges, and reports such as the available books report, issued books report and fine report are generated using SQL queries and views.
 
The project was developed progressively over thirteen weeks, covering requirement analysis, database design, DDL and DML, SQL functions, joins and set operators, user management, PL/SQL blocks, cursors, procedures, functions, packages, triggers and system integration.
 
**Keywords:** Oracle, SQL, PL/SQL, Library Management, ER Model, Normalization, Triggers, Packages
 
---
 
 
## TABLE OF CONTENTS
 
| Chapter | Title |
|---|---|
| | [Declaration](#declaration) |
| | [Abstract](#abstract) |
| | [Acknowledgement](#acknowledgement) |
| 1 | [Introduction to Database](#1-introduction-to-database) |
| 1.1 | Database Environment System |
| 1.2 | Advantages of Using the DBMS Approach |
| 1.3 | Architecture of Database |
| 2 | [Introduction to Project](#2-introduction-to-project) |
| 2.1 | Brief Description |
| 2.2 | Scope |
| 2.3 | Table Description (2.3.1 – 2.3.11) |
| | **Design** |
| 2.4 | Entity Relationship Diagram |
| 2.5 | Normalization |
| 2.6 | Schema Diagram |
| | **Hardware and Software Requirements** |
| 2.7 | Functional and Non-functional Requirements |
| 2.8 | Hardware Requirements |
| 2.9 | Software Requirements |
| | [Conclusion and Future Enhancements](#conclusion-and-future-enhancements) |
| | [References](#references) |
| | [Appendix A – Code Snippets](#appendix-a--code-snippets) |
| | [Appendix B – Screenshots](#appendix-b--screenshots) |
 
### LIST OF FIGURES
 
| Fig No. | Title |
|---|---|
| 1.1 | Simplified database environment system |
| 1.2 | Three-schema architecture of DBMS |
| 3.1 | ER Diagram of the Online Library Management System |
| 3.2 | Schema diagram in Third Normal Form |
| A.1 | Database connection and user creation |
| A.2 | Select query output |
| A.3 | Update query output |
 
### LIST OF TABLES
 
| Table No. | Title |
|---|---|
| 2.1 | CATEGORY |
| 2.2 | PUBLISHER |
| 2.3 | AUTHOR |
| 2.4 | USER_ROLE |
| 2.5 | BOOK |
| 2.6 | BOOK_AUTHOR |
| 2.7 | LIB_USER |
| 2.8 | MEMBER |
| 2.9 | BOOK_ISSUE |
| 2.10 | BOOK_RETURN |
| 2.11 | FINE |
 
---
 
# 1. INTRODUCTION TO DATABASE
 
A **database** is an organized collection of related data that represents some aspect of the real world. A **Database Management System (DBMS)** is the software that lets users define, create, maintain and control access to the database. Together, the database, the DBMS software and the application programs form a **database system**.
 
## 1.1 Database Environment System
 
A database system involves hardware, software, data, procedures and people.
 
<img width="610" height="553" alt="image" src="https://github.com/user-attachments/assets/b861cd5d-315a-4e33-bad4-b001e7209216" />

 
*Fig 1.1 Simplified database environment system*
 
**Users of a database**
 
| User | Role |
|---|---|
| Database Administrator (DBA) | Has ultimate authority over the database: authorizes access, monitors use, handles security, backup and recovery. |
| Database Designer | Identifies the data to be stored and chooses structures to represent it. |
| End Users | Query, update and generate reports. Types: naive/parametric, casual, sophisticated and stand-alone users. |
| System Analysts and Application Programmers | Determine requirements and implement them as programs. |
 
**Key terms**
 
| Term | Meaning |
|---|---|
| Entity | A real-world object about which data is stored (Book, Member). |
| Attribute | A property of an entity (Title, ISBN). |
| Relationship | An association between entities (Member borrows Book). |
| Schema | The overall design of the database (intension). Changes rarely. |
| Instance / State | The data in the database at a particular moment (extension). Changes often. |
 
## 1.2 Advantages of Using the DBMS Approach
 
1. **Controlling redundancy** — related data is stored once, reducing duplication.
2. **Restricting unauthorized access** — accounts, roles and privileges control who can do what.
3. **Persistent storage** for data and program objects.
4. **Efficient storage structures and search** — indexing makes retrieval fast.
5. **Backup and recovery** from hardware or software failures.
6. **Multiple user interfaces** — query languages, forms and programming interfaces.
7. **Representing complex relationships** among data.
8. **Enforcing integrity constraints** — primary key, foreign key, unique, check and not null.
9. **Rules and actions** through triggers, which fire automatically on database events.
10. **Reduced development time** and consistent, up-to-date information.
 
## 1.3 Architecture of Database
 
The **ANSI/SPARC three-schema architecture** separates user applications from the physical database.
 
<img width="420" height="392" alt="image" src="https://github.com/user-attachments/assets/0bfcdce1-08cf-4bf7-800d-d7e5ba89b503" />

 
*Fig 1.2 Architecture of DBMS*
 
| Level | Also called | Describes |
|---|---|---|
| External | View level | The part of the database relevant to one user group; many views are possible. |
| Conceptual | Logical level | Entities, attributes, relationships and constraints of the whole database. |
| Internal | Physical level | File organization, indexes and access paths. |
 
**Mappings:** the *external/conceptual* mapping converts a view request into a conceptual request; the *conceptual/internal* mapping locates the stored records.
 
**Data independence**
 
- **Logical data independence** — the conceptual schema can change (for example, adding a column) without changing external schemas or application programs.
- **Physical data independence** — the internal schema can change (for example, adding an index) without changing the conceptual schema.
 
In this project, a `CREATE VIEW` statement implements the external level, `CREATE TABLE` implements the conceptual level, and Oracle tablespaces and datafiles form the internal level.
 
---
 
# 2. INTRODUCTION TO PROJECT
 
## 2.1 Brief Description
 
The **Online Library Management System** is a centralized Oracle database application for a college library. Librarians use it to manage books, members, categories, authors, publishers, issue and return transactions, fines and user information. Students and faculty can search for books, check availability and view their borrowing history. The database administrator manages users, roles, privileges, tablespaces and backup.
 
The project follows this workflow:
 
1. A student or faculty member is registered as a library member.
2. The librarian adds book details.
3. The member searches for a book and the system checks availability.
4. If copies are available, the book is issued with an issue date and a due date.
5. On return, the return date is recorded and the stock is updated.
6. If the book is late, a fine is generated and its payment status is maintained.
 
## 2.2 Scope
 
**Included**
 
- Library member registration and membership details
- User accounts, roles and access privileges
- Book, category, author and publisher management
- Book issue and book return management
- Fine calculation and payment tracking
- Search and report generation (available, issued, returned, fine and member reports)
- Database administration: users, tablespaces, roles, privileges
- Transaction management using COMMIT, ROLLBACK and SAVEPOINT
 
**Not included**
 
- Graphical front end or web interface (the project is at database level)
- Online payment gateway and notification services
 
**Modules**
 
| Module | Function |
|---|---|
| Library Member | Registration, personal, contact and membership details |
| User Management | Accounts, roles, login credentials, privileges |
| Book Management | Book details, ISBN, title, category, author, publisher |
| Book Category, Author, Publisher | Master data |
| Book Issue | Issue date, due date, borrower |
| Book Return | Return date, fine calculation |
| Fine Management | Fine details, payment status, outstanding amount |
| Reports | Available, issued, returned, fine and member reports |
| Database Administration | Users, tablespaces, roles, privileges, backup information |
 
## 2.3 Table Description
 
The design contains **eleven tables**. PK = Primary Key, FK = Foreign Key.
 
### 2.3.1 CATEGORY
 
*Table 2.1 CATEGORY*
 
| Column | Data Type | Constraint |
|---|---|---|
| category_id | NUMBER(6) | PRIMARY KEY |
| category_name | VARCHAR2(50) | NOT NULL, UNIQUE |
| description | VARCHAR2(200) | — |
 
### 2.3.2 PUBLISHER
 
*Table 2.2 PUBLISHER*
 
| Column | Data Type | Constraint |
|---|---|---|
| publisher_id | NUMBER(6) | PRIMARY KEY |
| publisher_name | VARCHAR2(100) | NOT NULL |
| contact_no | VARCHAR2(15) | — |
| address | VARCHAR2(200) | — |
| email | VARCHAR2(100) | UNIQUE |
 
### 2.3.3 AUTHOR
 
*Table 2.3 AUTHOR*
 
| Column | Data Type | Constraint |
|---|---|---|
| author_id | NUMBER(6) | PRIMARY KEY |
| author_name | VARCHAR2(100) | NOT NULL |
| biography | VARCHAR2(500) | — |
 
### 2.3.4 USER_ROLE
 
*Table 2.4 USER_ROLE*
 
| Column | Data Type | Constraint |
|---|---|---|
| role_id | NUMBER(4) | PRIMARY KEY |
| role_name | VARCHAR2(30) | NOT NULL, UNIQUE |
 
### 2.3.5 BOOK
 
*Table 2.5 BOOK*
 
| Column | Data Type | Constraint |
|---|---|---|
| book_id | NUMBER(6) | PRIMARY KEY |
| isbn | VARCHAR2(20) | NOT NULL, UNIQUE |
| title | VARCHAR2(150) | NOT NULL |
| category_id | NUMBER(6) | FK → CATEGORY(category_id) |
| publisher_id | NUMBER(6) | FK → PUBLISHER(publisher_id) |
| price | NUMBER(8,2) | CHECK (price >= 0) |
| total_copies | NUMBER(4) | CHECK (total_copies >= 0), DEFAULT 1 |
| available_copies | NUMBER(4) | CHECK (available_copies >= 0) |
 
### 2.3.6 BOOK_AUTHOR
 
Junction table resolving the many-to-many relationship between BOOK and AUTHOR.
 
*Table 2.6 BOOK_AUTHOR*
 
| Column | Data Type | Constraint |
|---|---|---|
| book_id | NUMBER(6) | PK (part 1), FK → BOOK(book_id) |
| author_id | NUMBER(6) | PK (part 2), FK → AUTHOR(author_id) |
 
### 2.3.7 LIB_USER
 
*Table 2.7 LIB_USER*
 
| Column | Data Type | Constraint |
|---|---|---|
| user_id | NUMBER(6) | PRIMARY KEY |
| username | VARCHAR2(30) | NOT NULL, UNIQUE |
| password | VARCHAR2(100) | NOT NULL |
| role_id | NUMBER(4) | FK → USER_ROLE(role_id) |
| email | VARCHAR2(100) | UNIQUE |
| created_date | DATE | DEFAULT SYSDATE |
 
### 2.3.8 MEMBER
 
*Table 2.8 MEMBER*
 
| Column | Data Type | Constraint |
|---|---|---|
| member_id | NUMBER(6) | PRIMARY KEY |
| member_name | VARCHAR2(100) | NOT NULL |
| dob | DATE | — |
| address | VARCHAR2(200) | — |
| phone | VARCHAR2(15) | — |
| email | VARCHAR2(100) | NOT NULL, UNIQUE |
| membership_date | DATE | DEFAULT SYSDATE |
| membership_type | VARCHAR2(20) | CHECK (membership_type IN ('STUDENT','FACULTY')) |
| user_id | NUMBER(6) | FK → LIB_USER(user_id) |
 
### 2.3.9 BOOK_ISSUE
 
*Table 2.9 BOOK_ISSUE*
 
| Column | Data Type | Constraint |
|---|---|---|
| issue_id | NUMBER(8) | PRIMARY KEY |
| book_id | NUMBER(6) | NOT NULL, FK → BOOK(book_id) |
| member_id | NUMBER(6) | NOT NULL, FK → MEMBER(member_id) |
| issue_date | DATE | NOT NULL, DEFAULT SYSDATE |
| due_date | DATE | NOT NULL |
| status | VARCHAR2(15) | CHECK (status IN ('ISSUED','RETURNED')), DEFAULT 'ISSUED' |
 
### 2.3.10 BOOK_RETURN
 
*Table 2.10 BOOK_RETURN*
 
| Column | Data Type | Constraint |
|---|---|---|
| return_id | NUMBER(8) | PRIMARY KEY |
| issue_id | NUMBER(8) | NOT NULL, UNIQUE, FK → BOOK_ISSUE(issue_id) |
| return_date | DATE | NOT NULL, DEFAULT SYSDATE |
 
### 2.3.11 FINE
 
*Table 2.11 FINE*
 
| Column | Data Type | Constraint |
|---|---|---|
| fine_id | NUMBER(8) | PRIMARY KEY |
| return_id | NUMBER(8) | NOT NULL, UNIQUE, FK → BOOK_RETURN(return_id) |
| fine_amount | NUMBER(6,2) | CHECK (fine_amount >= 0), DEFAULT 0 |
| payment_status | VARCHAR2(10) | CHECK (payment_status IN ('PAID','UNPAID')), DEFAULT 'UNPAID' |
| payment_date | DATE | — |
 
---
 
# DESIGN
 
## 2.4 Entity Relationship Diagram
 
The ER model was prepared from the requirement analysis. The main entities are Member, User, Role, Book, Category, Author, Publisher, Book Issue, Book Return and Fine.
 
<img width="606" height="817" alt="image" src="https://github.com/user-attachments/assets/d1166c9b-337c-4bd7-9be3-f6e69365a4d2" />

*Fig 3.1 ER Diagram*
 
**Relationships and cardinality**
 
| Parent | Child | Cardinality | Foreign key |
|---|---|---|---|
| CATEGORY | BOOK | 1 : N | book.category_id |
| PUBLISHER | BOOK | 1 : N | book.publisher_id |
| BOOK | BOOK_AUTHOR | 1 : N | book_author.book_id |
| AUTHOR | BOOK_AUTHOR | 1 : N | book_author.author_id |
| USER_ROLE | LIB_USER | 1 : N | lib_user.role_id |
| LIB_USER | MEMBER | 1 : 1 (optional) | member.user_id |
| MEMBER | BOOK_ISSUE | 1 : N | book_issue.member_id |
| BOOK | BOOK_ISSUE | 1 : N | book_issue.book_id |
| BOOK_ISSUE | BOOK_RETURN | 1 : 1 | book_return.issue_id |
| BOOK_RETURN | FINE | 1 : 1 (optional) | fine.return_id |
 
BOOK and AUTHOR have a many-to-many relationship, implemented through the BOOK_AUTHOR junction table.
 
**ER to relational mapping rules applied**
 
| ER construct | Mapping |
|---|---|
| Strong entity | Table with its key as PRIMARY KEY |
| 1:N relationship | PK of the "1" side becomes FK on the "N" side |
| 1:1 relationship | PK of one side placed as FK (unique) on the other |
| M:N relationship | New junction table with composite primary key |
 
**Business rules**
 
- Only registered members can borrow books, and only available books can be issued.
- Every issue has an issue date and a due date; the due date must not be earlier than the issue date.
- A returned book becomes available again.
- A fine is generated only when a book is returned after its due date (₹5 per overdue day).
- Only authorized users can perform administrative operations; transaction history is preserved.
 
## 2.5 Normalization
 
Normalization removes redundancy and update anomalies by decomposing relations using functional dependencies.
 
**Unnormalized relation**
 
```
LIBRARY_RECORD(issue_id, issue_date, due_date, member_id, member_name, member_email,
               book_id, isbn, title, category_name, publisher_name, publisher_contact,
               author_names, return_date, fine_amount)
```
 
**First Normal Form (1NF)** — attributes must be atomic and there must be no repeating groups. `author_names` held several authors in one cell, so each author is placed in a separate row (later moved to BOOK_AUTHOR).
 
**Second Normal Form (2NF)** — remove partial dependencies on part of a composite key. With key (issue_id, book_id, author_id):
 
- issue_id → issue_date, due_date, member_id
- book_id → isbn, title, category_name, publisher_name
- author_id → author_name
 
These are separated into BOOK_ISSUE, BOOK, AUTHOR and the junction table BOOK_AUTHOR.
 
**Third Normal Form (3NF)** — remove transitive dependencies (non-key attribute determining another non-key attribute):
 
- member_id → member_name, member_email (moved to MEMBER)
- category_id → category_name (moved to CATEGORY)
- publisher_id → publisher_name, publisher_contact (moved to PUBLISHER)
- return_id → return_date, and the fine details depend on the return (moved to BOOK_RETURN and FINE)
 
| Normal form | Problem removed | Result |
|---|---|---|
| 1NF | Repeating / multi-valued attribute | Separate rows per author |
| 2NF | Partial dependency | BOOK, AUTHOR, BOOK_ISSUE, BOOK_AUTHOR |
| 3NF | Transitive dependency | CATEGORY, PUBLISHER, MEMBER, BOOK_RETURN, FINE |
 
## 2.6 Schema Diagram
 
<img width="739" height="493" alt="image" src="https://github.com/user-attachments/assets/1625d405-a766-4bc1-b7a5-9f255ad19573" />

 
*Fig 3.2 Schema diagram in Third Normal Form*
 
---
 
# HARDWARE AND SOFTWARE REQUIREMENTS
 
## 2.7 Functional and Non-functional Requirements
 
### 2.7.1 Functional or Specific Requirements
 
The system shall:
 
1. Register library members and maintain member details.
2. Create and manage user accounts, roles and privileges.
3. Add, update and search books; manage categories, authors and publishers.
4. Check book availability.
5. Issue books to members and record issue and due dates.
6. Record returned books and update the available stock.
7. Calculate fines for late returns and maintain payment status.
8. Generate the available books, issued books, returned books, fine and member reports.
9. Restrict administrative functions to authorized users.
 
### 2.7.2 Non-functional Requirements
 
| Requirement | Description |
|---|---|
| Data integrity | Constraints and triggers prevent invalid and inconsistent data. |
| Reliability | Transactions are stored accurately using COMMIT and ROLLBACK. |
| Performance | Searches and reports execute efficiently using keys and indexes. |
| Maintainability | Database objects are organized into procedures, functions and packages and are documented. |
| Scalability | The database supports growth in books, members and transactions. |
| Backup and recovery | Data is protected against accidental loss. |
 
#### 2.7.2.1 Security Requirements
 
- Each person or application uses a separate database account.
- Privileges follow the principle of least privilege; roles group privileges (for example `LIB_STAFF_ROLE`, `LIB_VIEWER_ROLE`).
- The `DBA` privilege is not given to ordinary users.
- Passwords must be strong; unused accounts are locked.
- Application tables and triggers are created in the application schema, not in `SYS`.
- Backups are taken before destructive operations.
 
## 2.8 Hardware Requirements
 
| Component | Minimum requirement |
|---|---|
| Processor | Intel Core i3 or equivalent, 2 GHz or higher |
| RAM | 4 GB (8 GB recommended) |
| Hard disk | 20 GB free space |
| Display | 1366 × 768 resolution |
| Other | Keyboard, mouse and a backup storage device |
 
## 2.9 Software Requirements
 
| Component | Requirement |
|---|---|
| Database | Oracle Database (Oracle9i as per the course plan; practical work executed on Oracle Database XE) |
| Language | SQL and PL/SQL |
| Tool | SQL*Plus |
| Operating system | Windows 10 / 11 |
| Version control | Git and GitHub |
| Design tools | draw.io or similar for ER and schema diagrams |
 
---
 
# CONCLUSION AND FUTURE ENHANCEMENTS
 
## Conclusion
 
The Online Library Management System demonstrates how database design principles and Oracle SQL/PL/SQL programming can automate the work of a college library. Starting from requirement analysis and an ER model, a normalized schema of eleven tables was created with primary keys, foreign keys and constraints. DML and SQL queries using functions, joins and set operators generate the required information. Stored procedures, functions, packages and triggers enforce business rules such as availability checking, stock updates and fine calculation inside the database, while users, roles and privileges secure the data.
 
The project gave practical experience in database design, SQL, PL/SQL, database administration and testing.
 
## Future Enhancements
 
- A web or mobile front end connected to the Oracle database
- Online reservation of books and email/SMS reminders for due dates
- Online fine payment
- Barcode or RFID based issue and return
- Support for e-books and digital resources
- Dashboards and analytics on borrowing trends
- Scheduled backups using Oracle tools, and password hashing for stored credentials
- Cloud deployment
 
---
 
# REFERENCES
 
1. Elmasri, R. and Navathe, S. B., *Fundamentals of Database Systems*, Pearson.
2. Silberschatz, A., Korth, H. F. and Sudarshan, S., *Database System Concepts*, McGraw-Hill.
3. Rick F. van der Lans / Oracle Corporation, *Oracle Database SQL Language Reference*.
4. Oracle Corporation, *Oracle Database PL/SQL Language Reference*.
5. Oracle Corporation, *Oracle Database Security Guide*.
6. Course material and weekly notes, Course 2526K33B — RDBMS and Oracle PL/SQL.
7. GitHub repository of this project: **[repository link]**
 
---
 
# APPENDIX A – CODE SNIPPETS
 
## A.1 Database Connection and User Management
 
Run as an administrator in the pluggable database (`XEPDB1`).
 
```sql
CREATE USER LIB_ADMIN  IDENTIFIED BY "<password>" DEFAULT TABLESPACE USERS TEMPORARY TABLESPACE TEMP;
CREATE USER LIB_STAFF  IDENTIFIED BY "<password>" DEFAULT TABLESPACE USERS TEMPORARY TABLESPACE TEMP;
CREATE USER LIB_VIEWER IDENTIFIED BY "<password>" DEFAULT TABLESPACE USERS TEMPORARY TABLESPACE TEMP;
 
GRANT CREATE SESSION TO LIB_ADMIN, LIB_STAFF, LIB_VIEWER;
GRANT CREATE TABLE, CREATE VIEW, CREATE SEQUENCE, CREATE PROCEDURE,
      CREATE TRIGGER, CREATE ROLE TO LIB_ADMIN;
ALTER USER LIB_ADMIN QUOTA UNLIMITED ON USERS;
 
CONNECT LIB_ADMIN/<password>@localhost:1521/XEPDB1
SHOW USER;
```
 
## A.2 Table Creation (DDL)
 
```sql
CREATE TABLE category (
    category_id   NUMBER(6) PRIMARY KEY,
    category_name VARCHAR2(50) NOT NULL UNIQUE,
    description   VARCHAR2(200)
);
 
CREATE TABLE publisher (
    publisher_id   NUMBER(6) PRIMARY KEY,
    publisher_name VARCHAR2(100) NOT NULL,
    contact_no     VARCHAR2(15),
    address        VARCHAR2(200),
    email          VARCHAR2(100) UNIQUE
);
 
CREATE TABLE author (
    author_id   NUMBER(6) PRIMARY KEY,
    author_name VARCHAR2(100) NOT NULL,
    biography   VARCHAR2(500)
);
 
CREATE TABLE user_role (
    role_id   NUMBER(4) PRIMARY KEY,
    role_name VARCHAR2(30) NOT NULL UNIQUE
);
 
CREATE TABLE book (
    book_id          NUMBER(6) PRIMARY KEY,
    isbn             VARCHAR2(20) NOT NULL UNIQUE,
    title            VARCHAR2(150) NOT NULL,
    category_id      NUMBER(6) REFERENCES category(category_id),
    publisher_id     NUMBER(6) REFERENCES publisher(publisher_id),
    price            NUMBER(8,2) CHECK (price >= 0),
    total_copies     NUMBER(4) DEFAULT 1 CHECK (total_copies >= 0),
    available_copies NUMBER(4) CHECK (available_copies >= 0)
);
 
CREATE TABLE book_author (
    book_id   NUMBER(6) REFERENCES book(book_id),
    author_id NUMBER(6) REFERENCES author(author_id),
    CONSTRAINT pk_book_author PRIMARY KEY (book_id, author_id)
);
 
CREATE TABLE lib_user (
    user_id      NUMBER(6) PRIMARY KEY,
    username     VARCHAR2(30) NOT NULL UNIQUE,
    password     VARCHAR2(100) NOT NULL,
    role_id      NUMBER(4) REFERENCES user_role(role_id),
    email        VARCHAR2(100) UNIQUE,
    created_date DATE DEFAULT SYSDATE
);
 
CREATE TABLE member (
    member_id       NUMBER(6) PRIMARY KEY,
    member_name     VARCHAR2(100) NOT NULL,
    dob             DATE,
    address         VARCHAR2(200),
    phone           VARCHAR2(15),
    email           VARCHAR2(100) NOT NULL UNIQUE,
    membership_date DATE DEFAULT SYSDATE,
    membership_type VARCHAR2(20) CHECK (membership_type IN ('STUDENT','FACULTY')),
    user_id         NUMBER(6) REFERENCES lib_user(user_id)
);
 
CREATE TABLE book_issue (
    issue_id   NUMBER(8) PRIMARY KEY,
    book_id    NUMBER(6) NOT NULL REFERENCES book(book_id),
    member_id  NUMBER(6) NOT NULL REFERENCES member(member_id),
    issue_date DATE DEFAULT SYSDATE NOT NULL,
    due_date   DATE NOT NULL,
    status     VARCHAR2(15) DEFAULT 'ISSUED' CHECK (status IN ('ISSUED','RETURNED')),
    CONSTRAINT chk_due_date CHECK (due_date >= issue_date)
);
 
CREATE TABLE book_return (
    return_id   NUMBER(8) PRIMARY KEY,
    issue_id    NUMBER(8) NOT NULL UNIQUE REFERENCES book_issue(issue_id),
    return_date DATE DEFAULT SYSDATE NOT NULL
);
 
CREATE TABLE fine (
    fine_id        NUMBER(8) PRIMARY KEY,
    return_id      NUMBER(8) NOT NULL UNIQUE REFERENCES book_return(return_id),
    fine_amount    NUMBER(6,2) DEFAULT 0 CHECK (fine_amount >= 0),
    payment_status VARCHAR2(10) DEFAULT 'UNPAID' CHECK (payment_status IN ('PAID','UNPAID')),
    payment_date   DATE
);
 
CREATE SEQUENCE issue_seq  START WITH 1 INCREMENT BY 1;
CREATE SEQUENCE return_seq START WITH 1 INCREMENT BY 1;
CREATE SEQUENCE fine_seq   START WITH 1 INCREMENT BY 1;
```
 
## A.3 Sample Records and DML
 
```sql
INSERT INTO category  VALUES (1, 'Computer Science', 'Computing books');
INSERT INTO publisher VALUES (1, 'Tech Publications', '9876543210', 'Chennai', 'info@techpub.example');
INSERT INTO author    VALUES (1, 'A. Kumar', 'Database author');
INSERT INTO book      VALUES (201, 'ISBN201', 'Database Systems', 1, 1, 550, 5, 5);
INSERT INTO book_author VALUES (201, 1);
INSERT INTO member (member_id, member_name, email, membership_type)
       VALUES (101, 'Arun', 'arun@example.com', 'STUDENT');
COMMIT;
 
UPDATE book SET available_copies = 5 WHERE book_id = 201;
DELETE FROM member WHERE member_id = 105;
```
 
## A.4 Select Queries and Reports
 
```sql
-- Books with price filter and sorting
SELECT book_id, title, price FROM book WHERE price > 500 ORDER BY price DESC;
 
-- Availability status using CASE
SELECT title, available_copies,
       CASE WHEN available_copies > 0 THEN 'Available' ELSE 'Not Available' END AS book_status
FROM book;
 
-- Books in each category with more than one title
SELECT category_id, COUNT(*) AS book_count
FROM book GROUP BY category_id HAVING COUNT(*) > 1;
 
-- Issued books report (INNER JOIN)
SELECT i.issue_id, m.member_name, b.title, i.issue_date, i.due_date
FROM book_issue i
JOIN member m ON i.member_id = m.member_id
JOIN book b   ON i.book_id = b.book_id
WHERE i.status = 'ISSUED';
 
-- Members with no issues (LEFT OUTER JOIN)
SELECT m.member_id, m.member_name, i.issue_id
FROM member m LEFT OUTER JOIN book_issue i ON m.member_id = i.member_id
WHERE i.issue_id IS NULL;
 
-- Members who borrowed but never returned (set operator)
SELECT member_id FROM book_issue
MINUS
SELECT i.member_id FROM book_return r JOIN book_issue i ON r.issue_id = i.issue_id;
```
 
**Reports as views**
 
```sql
CREATE OR REPLACE VIEW available_books_v AS
SELECT book_id, title, available_copies FROM book WHERE available_copies > 0;
 
CREATE OR REPLACE VIEW fine_report_v AS
SELECT f.fine_id, m.member_name, b.title, f.fine_amount, f.payment_status
FROM fine f
JOIN book_return r ON f.return_id = r.return_id
JOIN book_issue i  ON r.issue_id = i.issue_id
JOIN member m      ON i.member_id = m.member_id
JOIN book b        ON i.book_id = b.book_id;
```
 
## A.5 Update Query with Transaction Control
 
```sql
UPDATE book SET available_copies = available_copies - 1 WHERE book_id = 201;
SAVEPOINT after_update;
-- verify the data before deciding
COMMIT;      -- or ROLLBACK TO after_update;
```
 
## A.6 Roles and Privileges
 
```sql
CREATE ROLE lib_staff_role;
CREATE ROLE lib_viewer_role;
GRANT SELECT, INSERT, UPDATE ON book   TO lib_staff_role;
GRANT SELECT                   ON member TO lib_viewer_role;
GRANT lib_staff_role  TO LIB_STAFF;
GRANT lib_viewer_role TO LIB_VIEWER;
 
REVOKE lib_staff_role FROM LIB_STAFF;
```
 
## A.7 Function: Fine Calculation
 
```sql
CREATE OR REPLACE FUNCTION calculate_fine(p_days NUMBER)
RETURN NUMBER
AS
BEGIN
    RETURN GREATEST(p_days, 0) * 5;   -- Rs. 5 per overdue day
END;
/
 
SELECT calculate_fine(5) AS fine_amount FROM dual;   -- 25
```
 
## A.8 Procedure with Exception Handling and Cursor
 
```sql
CREATE OR REPLACE PROCEDURE display_book(p_book_id IN NUMBER)
IS
    v_title book.title%TYPE;
BEGIN
    SELECT title INTO v_title FROM book WHERE book_id = p_book_id;
    DBMS_OUTPUT.PUT_LINE('Book Title: ' || v_title);
EXCEPTION
    WHEN NO_DATA_FOUND THEN
        DBMS_OUTPUT.PUT_LINE('Book not found');
END;
/
 
-- Member issue history using a cursor FOR loop
CREATE OR REPLACE PROCEDURE member_history(p_member_id IN NUMBER)
IS
    CURSOR c_hist IS
        SELECT i.issue_id, b.title, i.issue_date, i.due_date, i.status
        FROM book_issue i JOIN book b ON i.book_id = b.book_id
        WHERE i.member_id = p_member_id
        ORDER BY i.issue_date;
BEGIN
    FOR r IN c_hist LOOP
        DBMS_OUTPUT.PUT_LINE(r.issue_id || ' - ' || r.title || ' - ' || r.status);
    END LOOP;
END;
/
```
 
## A.9 Triggers
 
```sql
-- Validate book price before insert
CREATE OR REPLACE TRIGGER check_book_price
BEFORE INSERT ON book
FOR EACH ROW
BEGIN
    IF :NEW.price <= 0 THEN
        RAISE_APPLICATION_ERROR(-20001, 'Invalid book price');
    END IF;
END;
/
 
-- Reduce available copies when a book is issued
CREATE OR REPLACE TRIGGER trg_issue_stock
AFTER INSERT ON book_issue
FOR EACH ROW
BEGIN
    UPDATE book
    SET available_copies = available_copies - 1
    WHERE book_id = :NEW.book_id;
END;
/
 
-- On return: mark issue returned, restore stock, generate fine if late
CREATE OR REPLACE TRIGGER trg_return_process
AFTER INSERT ON book_return
FOR EACH ROW
DECLARE
    v_book_id book_issue.book_id%TYPE;
    v_due     book_issue.due_date%TYPE;
    v_fine    NUMBER;
BEGIN
    SELECT book_id, due_date INTO v_book_id, v_due
    FROM book_issue WHERE issue_id = :NEW.issue_id;
 
    UPDATE book_issue SET status = 'RETURNED' WHERE issue_id = :NEW.issue_id;
    UPDATE book SET available_copies = available_copies + 1 WHERE book_id = v_book_id;
 
    v_fine := calculate_fine(TRUNC(:NEW.return_date) - TRUNC(v_due));
    IF v_fine > 0 THEN
        INSERT INTO fine (fine_id, return_id, fine_amount, payment_status)
        VALUES (fine_seq.NEXTVAL, :NEW.return_id, v_fine, 'UNPAID');
    END IF;
END;
/
```
 
## A.10 Package: Library Operations
 
```sql
CREATE OR REPLACE PACKAGE library_pkg AS
    PROCEDURE issue_book (p_book_id NUMBER, p_member_id NUMBER, p_days NUMBER DEFAULT 14);
    PROCEDURE return_book(p_issue_id NUMBER);
    FUNCTION  member_fine_total(p_member_id NUMBER) RETURN NUMBER;
END library_pkg;
/
 
CREATE OR REPLACE PACKAGE BODY library_pkg AS
 
    PROCEDURE issue_book (p_book_id NUMBER, p_member_id NUMBER, p_days NUMBER DEFAULT 14) AS
        v_copies book.available_copies%TYPE;
        e_no_copies EXCEPTION;
    BEGIN
        SELECT available_copies INTO v_copies
        FROM book WHERE book_id = p_book_id FOR UPDATE;
 
        IF v_copies <= 0 THEN
            RAISE e_no_copies;
        END IF;
 
        INSERT INTO book_issue (issue_id, book_id, member_id, issue_date, due_date)
        VALUES (issue_seq.NEXTVAL, p_book_id, p_member_id, SYSDATE, SYSDATE + p_days);
        COMMIT;
        DBMS_OUTPUT.PUT_LINE('Book issued successfully');
    EXCEPTION
        WHEN e_no_copies THEN
            ROLLBACK;
            DBMS_OUTPUT.PUT_LINE('Cannot issue the book: no copies available.');
        WHEN NO_DATA_FOUND THEN
            DBMS_OUTPUT.PUT_LINE('Book not found');
    END issue_book;
 
    PROCEDURE return_book(p_issue_id NUMBER) AS
    BEGIN
        INSERT INTO book_return (return_id, issue_id, return_date)
        VALUES (return_seq.NEXTVAL, p_issue_id, SYSDATE);
        COMMIT;
        DBMS_OUTPUT.PUT_LINE('Book returned successfully');
    EXCEPTION
        WHEN DUP_VAL_ON_INDEX THEN
            ROLLBACK;
            DBMS_OUTPUT.PUT_LINE('This issue has already been returned');
    END return_book;
 
    FUNCTION member_fine_total(p_member_id NUMBER) RETURN NUMBER AS
        v_total NUMBER;
    BEGIN
        SELECT NVL(SUM(f.fine_amount), 0) INTO v_total
        FROM fine f
        JOIN book_return r ON f.return_id = r.return_id
        JOIN book_issue i  ON r.issue_id = i.issue_id
        WHERE i.member_id = p_member_id AND f.payment_status = 'UNPAID';
        RETURN v_total;
    END member_fine_total;
 
END library_pkg;
/
```
 
**Using the package**
 
```sql
SET SERVEROUTPUT ON;
EXEC library_pkg.issue_book(201, 101);
EXEC library_pkg.return_book(1);
SELECT library_pkg.member_fine_total(101) AS outstanding FROM dual;
```
 
## A.11 Data Dictionary Queries
 
```sql
SELECT table_name FROM user_tables ORDER BY table_name;
SELECT object_name, object_type, status
FROM user_objects WHERE object_type IN ('PROCEDURE','FUNCTION','PACKAGE','PACKAGE BODY');
SELECT trigger_name, table_name, status FROM user_triggers;
SHOW ERRORS;
```
 
## A.12 Testing Summary
 
| Test | Expected result |
|---|---|
| Insert a book with price ≤ 0 | Rejected by `check_book_price` |
| Issue a book with copies available | Issue record created, stock reduced by one |
| Issue a book with zero copies | Error message, no record created |
| Return a book on time | Status becomes RETURNED, stock restored, no fine |
| Return a book 4 days late | Fine of ₹20 created with status UNPAID |
| Delete a member with issue history | Rejected by foreign key constraint |
| `LIB_VIEWER` attempts INSERT on member | Insufficient privileges error |
 
---
 
# APPENDIX B – SCREENSHOTS
 
 screenshots captured from SQL*Plus / SQL Developer 
 
| No. | Title | 
|---|---|
| B.1 | Oracle login and connection to `XEPDB1` |
| B.2 | Users, roles and privileges creation | 
| B.3 | Table creation and `DESC` output | 
| B.4 | Sample records in all tables | 
| B.5 | SQL function and GROUP BY queries | 
| B.6 | Join and set operator queries | 
| B.7 | Procedures and functions execution | 
| B.8 | Cursor program output |
| B.9 | Package execution (issue and return) |
| B.10 | Trigger validation and fine generation | 
| B.11 | Available books and fine reports |
| B.12 | Permission test as `LIB_VIEWER` | 


<img width="1066" height="887" alt="image" src="https://github.com/user-attachments/assets/c6a76613-2c5d-44fe-bc16-439a659b03bb" />

<img width="1058" height="956" alt="image" src="https://github.com/user-attachments/assets/0d685b7e-8df6-4b07-9ad3-36497df0ae27" />

<img width="946" height="961" alt="image" src="https://github.com/user-attachments/assets/4bc11aff-e9bc-41b3-a6ad-2aa99278ab70" />

<img width="903" height="842" alt="image" src="https://github.com/user-attachments/assets/25bc6fff-ca42-45ee-94f9-dc627567e3a0" />

<img width="1030" height="811" alt="image" src="https://github.com/user-attachments/assets/b8c5aaa4-f79f-4bb5-a982-60af9197bd78" />

<img width="1195" height="910" alt="image" src="https://github.com/user-attachments/assets/673d2723-e213-4da1-b3c6-1d4441018d60" />

<img width="1195" height="910" alt="image" src="https://github.com/user-attachments/assets/7e3a9940-25ed-410a-a296-c4a4849d93bb" />

<img width="1135" height="837" alt="image" src="https://github.com/user-attachments/assets/5cc4a4c1-a942-45c1-9055-a5a80de32bd7" />

<img width="843" height="960" alt="image" src="https://github.com/user-attachments/assets/877e6d9c-46f5-46a1-8597-6cda9d9ad2ca" />

<img width="987" height="950" alt="Screenshot 2026-12-15 134330" src="https://github.com/user-attachments/assets/8a2a9e5c-9bce-413a-8952-bfc6cb7aa536" />
<img width="1093" height="946" alt="Screenshot 2026-12-15 134319" src="https://github.com/user-attachments/assets/7fec35c7-eab7-494e-ac82-4c34ca1256fd" />
<img width="1306" height="822" alt="Screenshot 2026-12-15 134311" src="https://github.com/user-attachments/assets/032ff30b-a787-4ff0-bf4e-7bdad91d5125" />
<img width="1050" height="925" alt="Screenshot 2026-12-15 134037" src="https://github.com/user-attachments/assets/c40c9feb-6ff8-4960-937f-be5647b8bbe3" />
<img width="1482" height="891" alt="Screenshot 2026-12-15 134028" src="https://github.com/user-attachments/assets/6ef19e2d-eb2b-44ac-920e-5a7d2c637cb5" />
<img width="1191" height="831" alt="Screenshot 2026-12-15 134013" src="https://github.com/user-attachments/assets/a89e149b-9241-4df3-b7d4-96e210afebb3" />
<img width="1110" height="680" alt="Screenshot 2026-12-15 133959" src="https://github.com/user-attachments/assets/a786e9ff-d569-43c2-b490-e47ac974cc2b" />
<img width="1903" height="946" alt="Screenshot 2026-12-15 133741" src="https://github.com/user-attachments/assets/fe5dd03e-213f-466a-b7a8-f8cb9265fc66" />
<img width="1872" height="725" alt="Screenshot 2026-12-15 133723" src="https://github.com/user-attachments/assets/fad262b0-9d93-42cb-8830-2b8159daee10" />
<img width="1195" height="452" alt="Screenshot 2026-12-15 133709" src="https://github.com/user-attachments/assets/f4489846-ca75-4f14-b493-6fea09a0f166" />
<img width="940" height="892" alt="Screenshot 2026-12-15 133646" src="https://github.com/user-attachments/assets/bffa5a1a-128c-41ed-a8ad-3f1d7ce1e886" />
<img width="991" height="955" alt="Screenshot 2026-12-15 133610" src="https://github.com/user-attachments/assets/b662f135-d27e-4092-a12f-af55e4574b00" />

<img width="860" height="460" alt="Screenshot 2026-12-15 135237" src="https://github.com/user-attachments/assets/76e5d546-f9fb-459c-8c69-173fbef2d77b" />
<img width="972" height="586" alt="Screenshot 2026-12-15 135227" src="https://github.com/user-attachments/assets/d9be25f7-fbab-4693-a386-923745add913" />

<img width="1566" height="275" alt="Screenshot 2026-12-15 135406" src="https://github.com/user-attachments/assets/46356f84-8538-4f80-96ec-c346ee783561" />
<img width="1166" height="928" alt="Screenshot 2026-12-15 135349" src="https://github.com/user-attachments/assets/d3d5f4e1-5d62-40f9-93c6-ecb870392a7e" />
<img width="1252" height="962" alt="Screenshot 2026-12-15 135340" src="https://github.com/user-attachments/assets/7079c7d4-7de1-4a7d-8f63-ced779690b0b" />
<img width="1202" height="421" alt="Screenshot 2026-12-15 135259" src="https://github.com/user-attachments/assets/5dc688cb-1224-4130-9b99-88cafc7a8168" />
<img width="1205" height="636" alt="Screenshot 2026-12-15 135245" src="https://github.com/user-attachments/assets/a01d162b-7bc3-4a19-969a-d156b0b58356" />


 
---
 
*End of Report*
 
