# Online Library Management System

> Converted from the uploaded Word document. Text and tables are included; embedded page images/diagrams are not reproduced as image files.

# ONLINE LIBRARY MANAGEMENT SYSTEM

## WEEK 1 – REQUIREMENT ANALYSIS AND SOFTWARE REQUIREMENT SPECIFICATION (SRS)

### Project Title

Online Library Management System

### Week 1 Task

Requirement Analysis

### Week 1 Objective

Analyze the business requirements of the Online Library Management System and prepare the Software Requirement Specification (SRS). Identify the system users, major modules, entities, attributes, relationships, and business rules required for database design.

# 1. Introduction

The Online Library Management System is a database application designed to manage the complete operations of a college library.

The system maintains information about:

Library members

Users and user accounts

Books

Book categories

Authors

Publishers

Book issue transactions

Book return transactions

Fines

Reports

Database security

The project is developed progressively throughout the semester using Database Management System concepts and Oracle9i technologies.

In Week 1, students do not begin with SQL table creation. Instead, they first understand the business requirements and determine what information the database must store and how different pieces of information are related.

# 2. Purpose of Requirement Analysis

Requirement analysis is the first stage of database application development.

The main purpose is to understand:

What problem the organization is facing.

What the proposed system should do.

Who will use the system.

What information must be stored.

What operations must be performed.

What relationships exist between different data items.

What rules the system must follow.

A database should not be designed directly from assumptions. The requirements must first be clearly identified and documented.

### Example

The requirement:

“The librarian should be able to issue a book to a student.”

From this requirement, we can identify:

A Librarian/User is performing the operation.

A Member/Student is borrowing the book.

A Book is being issued.

An Issue Transaction must be recorded.

An Issue Date must be stored.

A Due Date must be stored.

The book must be available before issuing.

The member must be registered.

Therefore, one simple business requirement can result in several database requirements.

# 3. Business Scenario

A college wants to digitize its library operations by developing an Online Library Management System.

Currently, library activities may involve manual records or separate systems for maintaining member information, books, issue transactions, returns, and fines.

The proposed system provides a centralized database where all library information can be stored and managed efficiently.

The librarian can:

Register library members.

Add and update book information.

Maintain book categories.

Maintain author information.

Maintain publisher information.

Issue books.

Record returned books.

Manage fines.

Generate reports.

Manage authorized users.

Students and faculty members can:

Search for books.

Check book availability.

View their borrowing information.

View their library account information.

The database administrator can manage:

Database users.

Roles.

Privileges.

Database objects.

Backup and recovery activities.

# 4. Problem Statement

A manual library management process can create several problems.

### Common Problems

Duplicate member records

Difficulty in finding books

Difficulty in checking book availability

Errors in issue and return records

Difficulty in tracking overdue books

Incorrect fine calculations

Difficulty in generating reports

Lack of proper access control

Difficulty in maintaining historical transaction information

### Proposed Solution

The Online Library Management System provides a centralized relational database that stores and manages all library-related information.

The system helps the library to maintain accurate records, track book transactions, calculate fines, generate reports, and control access to database operations.

# 5. Objectives of the System

The main objectives of the Online Library Management System are:

To maintain library member information.

To maintain book information.

To maintain author and publisher information.

To classify books using categories.

To record book issue transactions.

To record book return transactions.

To calculate and maintain fines.

To track book availability.

To generate useful library reports.

To provide secure access to the database.

To maintain data accuracy and consistency.

To reduce manual work in library operations.

# 6. Scope of the System

The system covers the following major activities:

### Library Member Management

Member registration

Personal information

Contact information

Membership details

### User Management

User accounts

Login credentials

User roles

Access privileges

### Book Management

Book details

ISBN number

Book title

Category

Author

Publisher

### Transaction Management

Book issue

Due date

Book return

Return date

Transaction status

### Fine Management

Fine amount

Payment status

Outstanding amount

### Reporting

Available books report

Issued books report

Returned books report

Fine report

Member report

# 7. Identification of System Users

A requirement analysis must identify all users who interact with the system.

## 7.1 Librarian

The librarian is the primary operational user.

The librarian can:

Register members.

Add books.

Update book details.

Manage categories.

Manage authors.

Manage publishers.

Issue books.

Record returns.

Manage fines.

Generate reports.

## 7.2 Student

A student is a library member.

The student can:

Search for books.

Check book availability.

View borrowing history.

View library account information.

## 7.3 Faculty Member

Faculty members can also be registered as library members.

They can:

Search books.

Check availability.

Borrow books.

View borrowing history.

View account information.

## 7.4 Database Administrator

The database administrator manages the database environment.

Responsibilities include:

Creating database users.

Creating roles.

Assigning privileges.

Managing database objects.

Maintaining database security.

Supporting backup and recovery.

# 8. Identification of Major Modules

The Online Library Management System contains the following modules:

Library Member Module

User Management Module

Book Management Module

Book Category Module

Author Module

Publisher Module

Book Issue Module

Book Return Module

Fine Management Module

Reports Module

Database Administration Module

Each module will later be converted into database tables, relationships, queries, procedures, functions, triggers, and other Oracle database objects.

# 9. Identification of Entities

An entity is a real-world object about which the database needs to store information.

For the Online Library Management System, the major entities are:

## 9.1 Member

Represents a student or faculty member who uses library services.

Possible information:

Member ID

Member Name

Member Type

Email

Phone

Address

Membership Date

## 9.2 User

Represents an account used to access the system.

Possible information:

User ID

Username

Password

Role

Account Status

## 9.3 Book

Represents a book maintained by the library.

Possible information:

Book ID

ISBN

Book Title

Category

Author

Publisher

Publication Year

## 9.4 Category

Represents the classification of books.

Possible information:

Category ID

Category Name

Description

## 9.5 Author

Stores information about book authors.

Possible information:

Author ID

Author Name

Biography

## 9.6 Publisher

Stores information about publishers.

Possible information:

Publisher ID

Publisher Name

Contact Number

Email

Address

## 9.7 Book Issue

Represents the transaction of issuing a book to a member.

Possible information:

Issue ID

Book ID

Member ID

Issue Date

Due Date

Issue Status

## 9.8 Book Return

Represents the return of an issued book.

Possible information:

Return ID

Issue ID

Return Date

## 9.9 Fine

Represents a fine associated with a book issue.

Possible information:

Fine ID

Issue ID

Fine Amount

Payment Status

Paid Amount

Outstanding Amount

# 10. Identification of Attributes

An attribute is a property or characteristic of an entity.

### Example

For the entity Member:

Member_ID

Member_Name

Member_Type

Email

Phone

Address

Here, Member_ID, Member_Name, Member_Type, Email, Phone, and Address are attributes of Member.

### Initial Attribute Identification

| Entity | Important Attributes |
| --- | --- |
| Member | Member_ID, Member_Name, Member_Type, Email, Phone, Address |
| User | User_ID, Username, Password, Role_ID, Account_Status |
| Book | Book_ID, ISBN, Title, Category_ID, Author_ID, Publisher_ID |
| Category | Category_ID, Category_Name, Description |
| Author | Author_ID, Author_Name, Biography |
| Publisher | Publisher_ID, Publisher_Name, Contact_Number, Email, Address |
| Book Issue | Issue_ID, Book_ID, Member_ID, Issue_Date, Due_Date, Status |
| Book Return | Return_ID, Issue_ID, Return_Date |
| Fine | Fine_ID, Issue_ID, Fine_Amount, Payment_Status, Outstanding_Amount |

These attributes are preliminary and may be modified during normalization and database schema design.

# 11. Primary Key

A Primary Key is an attribute or combination of attributes that uniquely identifies each record in a table.

### Examples

Member_ID → uniquely identifies a member.

Book_ID → uniquely identifies a book.

Author_ID → uniquely identifies an author.

Publisher_ID → uniquely identifies a publisher.

Category_ID → uniquely identifies a category.

Issue_ID → uniquely identifies an issue transaction.

Return_ID → uniquely identifies a return transaction.

Fine_ID → uniquely identifies a fine record.

### Example

If the Member table contains:

| Member_ID | Member_Name |
| --- | --- |
| M001 | Arun |
| M002 | Priya |
| M003 | Kumar |

Member_ID uniquely identifies every member.

Therefore:

Member_ID → Primary Key

# 12. Foreign Key

A Foreign Key is an attribute that refers to the primary key of another table.

Foreign keys are used to establish relationships between tables.

### Example

The Book Issue entity contains:

Issue_ID

Book_ID

Member_ID

Issue_Date

Due_Date

Here:

Book_ID refers to Book(Book_ID).

Member_ID refers to Member(Member_ID).

Therefore:

Book_ID → Foreign Key

Member_ID → Foreign Key

This allows the database to connect a book issue transaction with the correct book and member.

# 13. Identification of Relationships

A relationship describes how entities are associated with one another.

## 13.1 Member and Book Issue

A member can borrow books multiple times.

Therefore:

Member → Book Issue = One-to-Many

One member can have many issue transactions.

## 13.2 Book and Book Issue

A book can be issued multiple times over its lifetime.

Therefore:

Book → Book Issue = One-to-Many

## 13.3 Category and Book

A category can contain multiple books.

Therefore:

Category → Book = One-to-Many

## 13.4 Publisher and Book

One publisher can publish multiple books.

Therefore:

Publisher → Book = One-to-Many

## 13.5 Book Issue and Book Return

An issue transaction may eventually have a corresponding return transaction.

Therefore:

Book Issue → Book Return = One-to-Zero-or-One

## 13.6 Book Issue and Fine

An issue transaction may generate a fine if the book is returned late.

Therefore:

Book Issue → Fine = One-to-Zero-or-One

# 14. Business Rules

Business rules define the rules that the library system must follow.

Important business rules include:

Every member must have a unique Member_ID.

Every book must have a unique Book_ID.

Every category must have a unique Category_ID.

Every author must have a unique Author_ID.

Every publisher must have a unique Publisher_ID.

Only registered members can borrow books.

Only available books can be issued.

Every issue transaction must have an Issue Date.

Every issue transaction must have a Due Date.

Due Date must not be earlier than Issue Date.

A returned book should become available for future issue.

A fine may be generated when a book is returned after its due date.

Fine payment status must be maintained.

Only authorized users can perform administrative operations.

Transaction history should be maintained for future reference.

# 15. Functional Requirements

Functional requirements describe what the system must do.

The system shall:

Register library members.

Maintain member details.

Create and manage user accounts.

Manage user roles and privileges.

Add new books.

Update book information.

Manage categories.

Manage authors.

Manage publishers.

Search books.

Check book availability.

Issue books to members.

Record issue dates.

Calculate or maintain due dates.

Record returned books.

Calculate fines.

Maintain fine payment status.

Generate library reports.

Control access to administrative functions.

# 16. Non-Functional Requirements

Non-functional requirements describe the quality and operational characteristics of the system.

## Security

Only authorized users should access restricted operations.

## Data Integrity

The database should prevent invalid and inconsistent data.

## Reliability

Library transactions should be stored accurately.

## Performance

Book searches and reports should execute efficiently.

## Maintainability

Database objects should be organized and documented properly.

## Scalability

The database should support increasing numbers of books, members, and transactions.

## Backup and Recovery

Library data should be protected against accidental data loss.

# 17. Library Transaction Workflow

The basic library workflow is:

### Step 1 – Member Registration

The student or faculty member is registered as a library member.

### Step 2 – Book Registration

The librarian enters book details into the database.

### Step 3 – Book Search

The member searches for the required book.

### Step 4 – Availability Check

The librarian or system checks whether the book is available.

### Step 5 – Book Issue

If the book is available, it is issued to the member.

The system records:

Member

Book

Issue Date

Due Date

### Step 6 – Book Return

The member returns the book.

The system records:

Issue Transaction

Return Date

### Step 7 – Fine Calculation

If the book is returned late, a fine is generated according to the library policy.

### Step 8 – Fine Payment

The payment status is updated.

### Step 9 – Book Availability Update

The returned book becomes available for future borrowing.

# 18. Software Requirement Specification (SRS)

The Software Requirement Specification (SRS) is a formal document that describes the requirements of the proposed system.

The SRS becomes the foundation for database design and implementation.

## Suggested SRS Structure

### 1. Introduction

Provides an overview of the project.

### 2. Purpose

Explains why the system is being developed.

### 3. Scope

Defines what is included in the system.

### 4. Problem Statement

Explains the existing problem.

### 5. Objectives

Describes the goals of the system.

### 6. Users

Identifies the people who interact with the system.

### 7. Functional Requirements

Describes the operations performed by the system.

### 8. Non-Functional Requirements

Describes security, performance, reliability, and other quality requirements.

### 9. System Modules

Describes the major modules.

### 10. Data Requirements

Describes the information that must be stored.

### 11. Entities and Attributes

Lists the major database entities and their attributes.

### 12. Relationships

Defines relationships between entities.

### 13. Business Rules

Defines the rules that the database must follow.

### 14. Assumptions and Constraints

Documents system assumptions and limitations.

### 15. Reports

Lists reports expected from the system.

# 19. Requirement-to-Database Mapping

Requirement analysis helps convert business requirements into database components.

| Business Requirement | Database Component |
| --- | --- |
| Store member information | Member Table |
| Store book information | Book Table |
| Store categories | Category Table |
| Store author information | Author Table |
| Store publisher information | Publisher Table |
| Record book issue | Book Issue Table |
| Record book return | Book Return Table |
| Maintain fines | Fine Table |
| Manage system accounts | User Table |
| Control access | Roles and Privileges |
| Generate available books | SQL Query / Report |
| Generate fine report | SQL Query / Report |

# 20. Preliminary Database Entities

The initial database design can contain the following entities:

MEMBER

USER

BOOK

CATEGORY

AUTHOR

PUBLISHER

BOOK_ISSUE

BOOK_RETURN

FINE

These entities will be refined in the next stages of the project.

Students should not immediately create final tables because normalization and relationship analysis must be completed first.

# 21. Assumptions

The following assumptions are made for the project:

The system is designed for a college library.

Students and faculty members can become library members.

Each member has a unique membership ID.

Each book has a unique book ID.

Only authorized librarians can manage library transactions.

Fine rules are determined by the college library.

Oracle9i is used as the database environment.

Transaction history must be preserved.

Database security is managed using users, roles, and privileges.

# 22. Week 1 Student Activities

Students must complete the following activities:

Understand the business scenario.

Identify the problem.

Define the project objectives.

Identify system users.

Identify system modules.

Identify major entities.

Identify attributes for each entity.

Identify candidate primary keys.

Identify foreign-key requirements.

Identify relationships.

Determine relationship cardinality.

Write business rules.

Prepare functional requirements.

Prepare non-functional requirements.

Prepare the first version of the SRS.

Prepare a preliminary ER diagram.

# 23. Week 1 Deliverables

At the end of Week 1, students must submit:

### Deliverable 1 – Software Requirement Specification

The SRS should contain:

Project title

Introduction

Problem statement

Objectives

Scope

Users

Functional requirements

Non-functional requirements

Modules

Data requirements

Business rules

Assumptions

### Deliverable 2 – Entity List

Students must identify the major entities of the system.

### Deliverable 3 – Attribute List

Students must identify important attributes for every entity.

### Deliverable 4 – Relationship List

Students must identify relationships and cardinalities.

### Deliverable 5 – Preliminary ER Diagram

Students must prepare an initial ER diagram based on the identified entities and relationships.

# 24. Common Mistakes

Students should avoid the following mistakes:

Creating tables before understanding requirements.

Treating every attribute as an entity.

Repeating the same data unnecessarily.

Not identifying primary keys.

Not identifying foreign keys.

Ignoring relationships between entities.

Not defining business rules.

Treating a member and user account as exactly the same concept without considering their different purposes.

Ignoring transaction history.

Not considering book availability.

Not defining fine-related requirements.

Creating unnecessary attributes.

Designing tables without considering normalization.

# 25. Important Database Concepts Introduced in Week 1

## Entity

A real-world object represented in the database.

Example: Book, Member, Author.

## Attribute

A property of an entity.

Example: Book_Title, ISBN, Member_Name.

## Primary Key

Uniquely identifies a record.

Example: Book_ID.

## Foreign Key

Connects one table to another table.

Example: Member_ID in Book_Issue.

## Relationship

Represents an association between entities.

Example: Member issues Book.

## Cardinality

Defines how many records can participate in a relationship.

Example: One Member can have Many Issue Transactions.

## Business Rule

Defines how the organization operates.

Example: Only available books can be issued.

# 26. Expected Learning Outcome

After completing Week 1, students will be able to:

Explain the purpose of a database application.

Understand the business requirements of a library.

Identify system users.

Identify system modules.

Identify entities.

Identify attributes.

Identify primary keys.

Identify foreign keys.

Identify relationships.

Determine basic cardinality.

Define business rules.

Distinguish functional and non-functional requirements.

Prepare a Software Requirement Specification.

Prepare the initial information required for ER diagram development.

# 27. Week 1 Summary

Requirement analysis is the foundation of the Online Library Management System.

Before creating tables and writing SQL commands, students must understand the real-world library process.

The major activities of Week 1 are:

Business Scenario → Problem Identification → User Identification → Module Identification → Entity Identification → Attribute Identification → Relationship Identification → Business Rules → SRS Preparation

The output of Week 1 will be used in the next stage for:

ER Model → Normalization → Database Schema Design → Oracle Table Creation

Therefore, students must ensure that the requirements identified in Week 1 are clear, complete, and consistent.

## Week 1 Final Output

Software Requirement Specification (SRS) Entity and Attribute Identification Relationship Identification Business Rules Preliminary ER Diagram

These deliverables will form the foundation for Week 2 – ER Model, Functional Dependencies, and Database Normalization.

ER Model

The Entity-Relationship Model (ER Model) is a conceptual model for designing a database. This model represents the logical structure of a database, including entities, their attributes, and relationships between them.

Entity: An object that is stored as data. E.g: Student, Course, or Company.

Attribute: Properties that describe an entity. E.g: StudentID, CourseName, or EmployeeEmail.

Relationship: A connection between entities. E.g: Student enrolls in a Course.

<img width="1090" height="428" alt="image" src="https://github.com/user-attachments/assets/269de588-a31b-4522-991e-5515b20258a1" />


Components of ER Diagram

The graphical representation of this model is called an Entity-Relation Diagram (ERD).

ER Model in Database Design Process

We typically follow the below steps for designing a database for an application.

Gather the requirements (functional and data) by asking questions to the database users.

Create a logical or conceptual design of the database. This is where ER model plays a role. It is the most used graphical representation of the conceptual design of a database.

After this, focus on physical database design (like indexing) and external design (like views).

Uses of ER Diagrams in DBMS

ER diagrams represent the E-R model in a database, making them easy to convert into relations (tables).

These diagrams serve the purpose of real-world modeling of objects which makes them intently useful.

Unlike technical schemas, ER diagrams require no technical knowledge of the underlying DBMS used.

They visually model data and its relationships, making complex systems easier to understand.

Symbols Used in ER Model

ER Model is used to model the logical view of the system from a data perspective which consists of these symbols:

<img width="1090" height="599" alt="image" src="https://github.com/user-attachments/assets/0e415579-4fed-45df-8045-8366f7d149e2" />


Symbols used in ER Diagram

Entity

It represents a real-world object, concept or thing about which data is stored in a database. It act as a building block of a database. Tables in relational database represent these entities.

Example of entities:

Real-World Objects: Person, Car, Employee etc.

Concepts: Course, Event, Reservation etc.

Things: Product, Document, Device etc.

The entity type defines the structure of an entity, while individual instances of that type represent specific entities.

Types of Entity

There are two main types of entities:

1. Strong Entity

A type of entity that has a key Attribute that can uniquely identify each instance of the entity. A Strong Entity does not depend on any other Entity in the Schema for its identification. It has a primary key that ensures its uniqueness and is represented by a rectangle in an ER diagram.

2. Weak Entity

It cannot be uniquely identified by its own attributes alone. It depends on a strong entity to be identified. A weak entity is associated with an identifying entity (strong entity), which helps in its identification. A weak entity are represented by a double rectangle. The participation of weak entity types is always total. The relationship between the weak entity type and its identifying strong entity type is called identifying relationship and it is represented by a double diamond.

Example:

A company may store the information of dependents (Parents, Children, Spouse) of an Employee. But the dependents can't exist without the employee. So dependent will be a Weak Entity Type and Employee will be identifying entity type for dependent, which means it is Strong Entity Type.

Strong Entity and Weak Entity

Entity Set

Refers to an individual object of an entity type, and the collection of all entities of a particular type is called an entity set. For example, E1 is an entity that belongs to the entity type "Student," and the group of all students forms the entity set.

<img width="1106" height="384" alt="image" src="https://github.com/user-attachments/assets/c20a052f-0c6f-4194-a22b-25443679a47d" />


Entity Set

<img width="394" height="584" alt="image" src="https://github.com/user-attachments/assets/4738bae9-701b-4c27-91e1-63b07c3d17db" />


We can represent the entity sets in an ER Diagram but we can't represent individual entities because an entity is like a row in a table,

<img width="1087" height="725" alt="image" src="https://github.com/user-attachments/assets/1dac8e82-7291-4a85-9521-80a6a00fff35" />

