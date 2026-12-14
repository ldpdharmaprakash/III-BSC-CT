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

Entity Set

We can represent the entity sets in an ER Diagram but we can't represent individual entities because an entity is like a row in a table,

WEEK 2

Database Users, System Requirements, Data Modelling Concepts, Schemas, and the Three-Schema Architecture

This week builds directly on the Week 1 introduction to database systems. We move from "what a database is" to "who works with it, what it takes to build one, and how it is organised internally." By the end of these notes, you should be able to identify the different classes of database users, list the requirements gathered before a database is designed, define entities/attributes/relationships, distinguish a schema from an instance, explain the Three-Schema Architecture, describe the two forms of data independence, and argue the advantages of using a DBMS over file-based systems.

1. Database Users

A database system is used by people with very different goals, skills, and levels of access. DBMS textbooks classify these people into two broad groups: those who use and interact with the database daily (actors on the scene) and those who design, develop, and maintain the DBMS software itself (workers behind the scene).

1.1 Actors on the Scene (Database Users)

Database Administrator (DBA): the central authority who authorises access to the database, coordinates and monitors its use, and acquires software/hardware resources. The DBA also grants privileges, sets storage structures, and is responsible for security and recovery.

Database Designers: identify the data to be stored and choose appropriate structures to represent it, working closely with prospective users to understand and satisfy their requirements before the system is implemented.

End Users: the people whose jobs require access to the database for querying, updating, and generating reports; the database is built primarily to serve them. End users are further divided into four types:

Naïve / Parametric End Users — use a fixed, canned set of forms or pre-written transactions (e.g. bank tellers, reservation clerks, students checking a result portal).

Casual End Users — occasionally access the database, usually via a query interface, and need more sophisticated query languages (e.g. a mid-level manager requesting a monthly sales figure).

Sophisticated Users — engineers, scientists, and analysts who thoroughly understand the system and implement applications using DBMS facilities directly (e.g. writing complex SQL, using OLAP tools).

Stand-alone Users — maintain personal databases using ready-made packages with easy-to-use menus or graphical interfaces (e.g. a small shop owner using accounting software).

System Analysts and Application Programmers (Software Engineers): system analysts determine the requirements of end users, especially naïve and parametric users, and develop specifications for canned transactions; application programmers then implement these specifications as programs, and subsequently test, debug, document, and maintain them.

1.2 Workers Behind the Scene

These people are not interested in the database content itself, but rather in the design, development, and operation of the DBMS software and its environment.

DBMS System Designers and Implementers: design and implement the DBMS modules and interfaces as a software package.

Tool Developers: design and implement supporting tools — performance monitors, report generators, design aids — that are optional components of the DBMS environment.

Operators and Maintenance Personnel: the system administration personnel responsible for the actual day-to-day running and upkeep of the hardware and software environment for the database system.

| A very common exam question is: "Differentiate between a Casual User and a Naïve User." Remember: naïve users repeat the same canned transaction; casual users ask different, occasional questions using a query language. Another favourite: "Who has the ultimate authority over the database?" — Answer: the DBA. |
| --- |

2. System Requirements

Before any database is designed, its requirements must be systematically collected and analysed. This phase — Requirements Collection and Analysis — is the first step of the database design process and determines the scope, data content, and functionality expected of the system.

2.1 Requirements Collection and Analysis

Prospective database users describe their data requirements — what data will be stored and what applications will be built on it. Requirements are typically gathered by interviewing individual users or groups, studying existing manual or automated systems, examining documents/forms/reports, and observing business operations. The two broad categories of requirements collected are:

Data Requirements: the types of data to be stored, along with the entities, attributes, and relationships that must be captured to satisfy the users' information needs.

Functional Requirements: the user-defined operations (or transactions) to be applied to the database, including retrievals and updates. These are often specified using high-level descriptions such as data flow diagrams, sequence diagrams, or use-case descriptions.

2.2 Hardware, Software, and People Requirements

Beyond data and functional needs, a feasibility study also documents the practical resources required to build and run the system:

Hardware requirements — servers, storage capacity, backup devices, and network infrastructure sized for expected data volume and transaction load.

Software requirements — the DBMS itself, operating system, development tools, and any middleware needed to connect applications to the database.

People requirements — trained personnel such as DBAs, designers, and programmers to build, secure, and maintain the system.

Cost and time estimates — a feasibility study weighing the cost of building/maintaining the database system against the benefits it will provide to the organisation.

| Before your lab's mini-project (e.g. a Library or Hostel Management database), write a one-page requirements note listing: (1) who will use the system and how, (2) the main data items to store, (3) the main operations users need to perform. This mirrors real requirements analysis. |
| --- |

3. Entities, Attributes, and Relationships

Once requirements are known, the conceptual design phase represents the data using high-level concepts such as entities, attributes, and relationships — independent of any specific DBMS. This is the foundation of the Entity–Relationship (ER) model, which we will study formally next week, but the vocabulary begins here.

3.1 Entities

An entity is a "thing" or "object" in the real world that is distinguishable from all other objects — for example, a specific employee, a specific department, or a specific course. An entity has an independent existence and is described using a set of attributes.

Entity Type: a collection of similar entities described by the same set of attributes (e.g. the entity type EMPLOYEE).

Entity Set (Extension): the actual collection of entities belonging to a given entity type at a specific point in time.

3.2 Attributes

Each entity is described by attributes — particular properties that characterise it. For example, an EMPLOYEE entity may have attributes such as Name, Age, Address, and Salary. Attributes are classified as follows:

| Attribute Type | Description | Example |
| --- | --- | --- |
| Simple (Atomic) | Cannot be divided into smaller sub-parts. | Age, Salary |
| Composite | Can be divided into smaller sub-parts, each representing a more basic attribute. | Name (First, Middle, Last); Address (Door No., Street, City, Pincode) |
| Single-valued | Has only one value for a particular entity. | Date_of_Birth |
| Multi-valued | May hold more than one value for an entity. | Phone_Numbers, Degrees_Held |
| Derived | Value can be calculated/derived from other related attributes or entities. | Age (derived from Date_of_Birth); Years_of_Service |
| Stored | The base attribute from which a derived attribute is computed. | Date_of_Birth (stores the value Age is derived from) |
| Key Attribute | Has a distinct value for each individual entity; used to identify entities uniquely. | Employee_ID, Roll_Number |
| Null-valued | Applies when an entity has no applicable value, or the value is unknown. | Apartment_Number for a person with no apartment |

3.3 Relationships

A relationship is an association among two or more entities. For example, an employee WORKS_FOR a department, or a student ENROLLS_IN a course. A relationship type is a set of relationships of the same kind, and its degree is the number of participating entity types.

Degree of a Relationship: Unary (recursive — an entity relates to itself, e.g. an EMPLOYEE supervises another EMPLOYEE), Binary (two entity types — the most common), and Ternary (three entity types).

Cardinality Ratio: specifies the number of relationship instances an entity can participate in.

| Cardinality | Meaning | Example |
| --- | --- | --- |
| One-to-One (1:1) | An entity in A is related to at most one entity in B, and vice versa. | An EMPLOYEE manages one DEPARTMENT; a DEPARTMENT has one manager. |
| One-to-Many (1:N) | An entity in A can be related to many entities in B, but each entity in B relates to only one entity in A. | A DEPARTMENT has many EMPLOYEES; each EMPLOYEE works in one DEPARTMENT. |
| Many-to-Many (M:N) | Entities in A can relate to many entities in B, and vice versa. | A STUDENT enrols in many COURSES; a COURSE has many STUDENTS. |

Participation Constraint: Total participation (every entity must participate in the relationship, e.g. every EMPLOYEE must work for a DEPARTMENT) versus Partial participation (participation is optional, e.g. not every EMPLOYEE manages a DEPARTMENT).

| "Composite vs Multi-valued" is frequently confused — composite splits into sub-parts of ONE value (Name → First + Last); multi-valued holds MANY separate values of the same kind (Phone_Numbers). Be ready to draw a quick 1:1, 1:N, and M:N example from a college database (Student, Course, HOD) — a classic viva question. |
| --- |

4. Database Schemas

It is essential to distinguish between the description of a database (the schema) and the database itself (the state or instance).

Database Schema: the overall design or structure of the database — the entities, attributes, relationships, and constraints — specified during database design and expected to change only rarely. A schema is also called the intension of the database.

Database State / Instance: the actual data stored in the database at a particular moment in time. This is also called the extension of the database, and it changes every time data is inserted, updated, or deleted.

Schema Diagram: a diagrammatic display of some (usually not all) aspects of a database schema, where each object is called a schema construct (e.g. an entity type or a relationship type in an ER diagram).

Valid State: a database state that satisfies the structure and all constraints specified in the schema. When the database is first created, it is loaded into an initial state; it is then continuously updated to reach new, still-valid states over time.

A useful analogy: the schema is like the blueprint of a house (fixed, rarely changed), while the state/instance is like the furniture arrangement in the house at a given moment (changes frequently).

5. Three-Schema Architecture

The goal of the Three-Schema Architecture (proposed by ANSI/SPARC) is to separate the user applications from the physical database, so that each user group can view data at the appropriate level of abstraction. It defines three distinct levels of database description.

5.1 The Three Levels

| Level | Also Called | Describes |
| --- | --- | --- |
| External Level | View Level / User Views | Describes the part of the database relevant to a particular user group or application, hiding the rest. Many external views can exist for the same database. |
| Conceptual Level | Community / Logical Level | Describes the structure of the whole database for the community of users — all entities, attributes, relationships, and constraints — hiding physical storage details. |
| Internal Level | Physical / Storage Level | Describes how data is physically stored: file organisation, indexes, access paths, and storage allocation. |

Each user group refers only to its own external schema; the DBMS transforms a request specified on an external schema into a request against the conceptual schema, and then into a request on the internal schema for processing over the stored database.

5.2 Mappings Between Levels

External/Conceptual Mapping: defines the correspondence between a particular external view and the conceptual view, allowing the DBMS to convert an external-level request into a conceptual-level request.

Conceptual/Internal Mapping: defines the correspondence between the conceptual view and the physical database on storage, enabling the DBMS to find the actual stored record(s) needed to satisfy a conceptual-level request.

| In MySQL Workbench, a CREATE VIEW statement is a direct implementation of the External Level, while the CREATE TABLE (with its storage engine) reflects the Conceptual and Internal Levels working together. Try creating a view that hides certain columns of a table for a specific 'user'. |
| --- |

6. Data Independence

Data independence is the capacity to change the schema at one level of the Three-Schema Architecture without having to change the schema at the next higher level. It is one of the most important advantages the three-schema architecture provides.

| Type | Definition | Example |
| --- | --- | --- |
| Logical Data Independence | The ability to change the conceptual schema without having to change external schemas or application programs. Changes may be needed to add/remove entities, attributes, or relationships. | Adding a new attribute (e.g. Email) to the EMPLOYEE entity in the conceptual schema without breaking existing application programs. |
| Physical Data Independence | The ability to change the internal schema without having to change the conceptual (or external) schema. Changes may involve reorganising files, creating new indexes, or altering storage structures for performance. | Moving a table's storage from one type of file organisation to another, or adding an index, without changing any SQL queries that use it. |

Logical data independence is generally considered harder to achieve than physical data independence, since application programs are often heavily dependent on the logical (conceptual) structure of the data they access.

| A guaranteed exam/viva question: "Differentiate Logical and Physical Data Independence with an example." Anchor your answer to the Three-Schema Architecture: Logical = Conceptual↔External; Physical = Internal↔Conceptual. |
| --- |

7. Advantages of Using a DBMS

Traditional file-based systems store data in separate files managed independently by different application programs, which leads to serious problems. A DBMS is designed specifically to overcome these problems and offers the following advantages:

Controlling Redundancy: a DBMS allows related data to be stored in a single database, and views can be defined so applications still see only the data they need — reducing duplicate storage of the same fact.

Restricting Unauthorised Access: a DBMS provides a security and authorisation subsystem to create accounts and specify account restrictions, so only authorised users can access, and only in the ways they are permitted to.

Providing Persistent Storage for Program Objects and Data Types: databases can store complex data structures and objects directly, and modern object-relational systems allow user-defined data types.

Providing Storage Structures and Search Techniques: a DBMS provides efficient query processing, including indexing and hashing techniques, for fast and efficient access to data.

Providing Backup and Recovery: a DBMS provides facilities to recover from hardware or software failures, restoring the database to a consistent, correct state.

Providing Multiple User Interfaces: different types of users are supported through query languages for casual users, programming interfaces for application programmers, forms and menus for naïve users, and natural-language interfaces.

Representing Complex Relationships Among Data: a DBMS can represent a variety of complex relationships among data items and retrieve related data easily and efficiently.

Enforcing Integrity Constraints: most database systems provide capabilities for defining and enforcing constraints (e.g. key constraints, domain constraints, referential integrity) that must hold for the data.

Permitting Inferencing and Actions Through Rules: some database systems provide deduction rules for inferring new information, and active database systems provide triggers for automatic action.

Additional Advantages: reduced application-development time, availability of up-to-date information for all users, economies of scale by consolidating data and operations, and better data consistency across the organisation.

Summary

This week connected the people who use a database (DBA, designers, end users of four kinds, analysts, and programmers) to the process that builds one (requirements collection and analysis covering data, functional, hardware, software, and people needs). We then introduced the core modelling vocabulary — entities, attributes (simple, composite, single/multi-valued, derived, key), and relationships (degree and cardinality) — and distinguished a database schema from a database state. Finally, the Three-Schema Architecture (External, Conceptual, Internal) explained how data independence — logical and physical — is achieved, and we closed with the advantages a DBMS offers over traditional file-based systems.

WEEK 3

Relational Database Schema Design

Tables, Primary Keys, Foreign Keys, Constraints, and Relationships • Online Library Management System • Course Code 2526K33B

This week we move from the requirements gathered in Weeks 1–3 to a concrete relational database schema for the Online Library Management System project. Working as Database Designers, we identify the tables (relations), decide each table's primary key, connect tables together with foreign keys, and attach constraints that keep the data valid. This design is what we will implement using Oracle SQL DDL in Week 4.

1. From ER Model to Relational Schema

A relational schema is derived from the conceptual (ER) design using a standard set of mapping rules. Applying these rules mechanically ensures nothing from the ER model is lost when we move to tables.

| ER Construct | Relational Mapping Rule |
| --- | --- |
| Strong entity type | Becomes a table. Its key attribute becomes the table's PRIMARY KEY. |
| Weak entity type | Becomes a table whose primary key is the owner's key plus the weak entity's partial key; a FOREIGN KEY references the owner. |
| 1:1 relationship | Add the primary key of one table as a FOREIGN KEY in the other (commonly on the side with optional/partial participation). |
| 1:N relationship | Add the primary key of the "1" side as a FOREIGN KEY on the "N" side table. |
| M:N relationship | Create a new junction (bridge) table whose primary key is the combination of both participating tables' primary keys, each also a FOREIGN KEY. |
| Multi-valued attribute | Becomes its own table, with a FOREIGN KEY back to the owning entity's table. |

2. Business Requirements Recap

From the project brief: the system must manage library members, user accounts, books (with category, author, publisher), book-issue and book-return transactions, and fines — with search/report and administration support. Two important business rules drive the design below:

A book can have more than one author, and an author can write more than one book — a many-to-many relationship that needs a junction table.

A book belongs to exactly one category and is supplied by exactly one publisher — both many-to-one relationships.

Every issue transaction eventually has at most one return, and a return produces a fine only when the book is late.

3. Identifying Tables, Keys, and Constraints

Applying the mapping rules to the library business requirements gives eleven tables. For each table below, the Constraint column shows the primary key, foreign keys, and any other constraint identified at the design stage; exact Oracle syntax is implemented in Week 4.

3.1 CATEGORY

Lookup table of book categories/genres (e.g. Fiction, Science, Reference).

| Column | Data Type | Constraint |
| --- | --- | --- |
| category_id | NUMBER(6) | PRIMARY KEY |
| category_name | VARCHAR2(50) | NOT NULL, UNIQUE |
| description | VARCHAR2(200) | — |

3.2 PUBLISHER

Publishing house details for each book.

| Column | Data Type | Constraint |
| --- | --- | --- |
| publisher_id | NUMBER(6) | PRIMARY KEY |
| publisher_name | VARCHAR2(100) | NOT NULL |
| contact_no | VARCHAR2(15) | — |
| address | VARCHAR2(200) | — |
| email | VARCHAR2(100) | UNIQUE |

3.3 AUTHOR

Author details. A book may have several authors, and an author may write several books (M:N).

| Column | Data Type | Constraint |
| --- | --- | --- |
| author_id | NUMBER(6) | PRIMARY KEY |
| author_name | VARCHAR2(100) | NOT NULL |
| biography | VARCHAR2(500) | — |

3.4 USER_ROLE

Lookup table of system roles (Admin, Librarian, Member).

| Column | Data Type | Constraint |
| --- | --- | --- |
| role_id | NUMBER(4) | PRIMARY KEY |
| role_name | VARCHAR2(30) | NOT NULL, UNIQUE |

3.5 BOOK

Core catalogue table — one row per book title. References CATEGORY and PUBLISHER (each many-to-one).

| Column | Data Type | Constraint |
| --- | --- | --- |
| book_id | NUMBER(6) | PRIMARY KEY |
| isbn | VARCHAR2(20) | NOT NULL, UNIQUE |
| title | VARCHAR2(150) | NOT NULL |
| category_id | NUMBER(6) | FOREIGN KEY -> CATEGORY(category_id) |
| publisher_id | NUMBER(6) | FOREIGN KEY -> PUBLISHER(publisher_id) |
| price | NUMBER(8,2) | CHECK (price >= 0) |
| total_copies | NUMBER(4) | CHECK (total_copies >= 0), DEFAULT 1 |
| available_copies | NUMBER(4) | CHECK (available_copies >= 0) |

3.6 BOOK_AUTHOR

Junction table that resolves the many-to-many relationship between BOOK and AUTHOR. Composite primary key.

| Column | Data Type | Constraint |
| --- | --- | --- |
| book_id | NUMBER(6) | PK (part 1), FOREIGN KEY -> BOOK(book_id) |
| author_id | NUMBER(6) | PK (part 2), FOREIGN KEY -> AUTHOR(author_id) |

3.7 LIB_USER

Login accounts for librarians, admins, and members (drives the User Management module).

| Column | Data Type | Constraint |
| --- | --- | --- |
| user_id | NUMBER(6) | PRIMARY KEY |
| username | VARCHAR2(30) | NOT NULL, UNIQUE |
| password | VARCHAR2(100) | NOT NULL |
| role_id | NUMBER(4) | FOREIGN KEY -> USER_ROLE(role_id) |
| email | VARCHAR2(100) | UNIQUE |
| created_date | DATE | DEFAULT SYSDATE |

3.8 MEMBER

Library members (students/faculty) who borrow books. Each member is optionally linked to a login account.

| Column | Data Type | Constraint |
| --- | --- | --- |
| member_id | NUMBER(6) | PRIMARY KEY |
| member_name | VARCHAR2(100) | NOT NULL |
| dob | DATE | — |
| address | VARCHAR2(200) | — |
| phone | VARCHAR2(15) | — |
| email | VARCHAR2(100) | NOT NULL, UNIQUE |
| membership_date | DATE | DEFAULT SYSDATE |
| membership_type | VARCHAR2(20) | CHECK (membership_type IN ('STUDENT','FACULTY')) |
| user_id | NUMBER(6) | FOREIGN KEY -> LIB_USER(user_id) |

3.9 BOOK_ISSUE

One row per book-issue transaction. Links a BOOK to the MEMBER who borrowed it.

| Column | Data Type | Constraint |
| --- | --- | --- |
| issue_id | NUMBER(8) | PRIMARY KEY |
| book_id | NUMBER(6) | NOT NULL, FOREIGN KEY -> BOOK(book_id) |
| member_id | NUMBER(6) | NOT NULL, FOREIGN KEY -> MEMBER(member_id) |
| issue_date | DATE | NOT NULL, DEFAULT SYSDATE |
| due_date | DATE | NOT NULL |
| status | VARCHAR2(15) | CHECK (status IN ('ISSUED','RETURNED')), DEFAULT 'ISSUED' |

3.10 BOOK_RETURN

Records the return event for an issued book. One-to-one with BOOK_ISSUE.

| Column | Data Type | Constraint |
| --- | --- | --- |
| return_id | NUMBER(8) | PRIMARY KEY |
| issue_id | NUMBER(8) | NOT NULL, UNIQUE, FOREIGN KEY -> BOOK_ISSUE(issue_id) |
| return_date | DATE | NOT NULL, DEFAULT SYSDATE |

3.11 FINE

Fine charged for a late return. One-to-one with BOOK_RETURN.

| Column | Data Type | Constraint |
| --- | --- | --- |
| fine_id | NUMBER(8) | PRIMARY KEY |
| return_id | NUMBER(8) | NOT NULL, UNIQUE, FOREIGN KEY -> BOOK_RETURN(return_id) |
| fine_amount | NUMBER(6,2) | CHECK (fine_amount >= 0), DEFAULT 0 |
| payment_status | VARCHAR2(10) | CHECK (payment_status IN ('PAID','UNPAID')), DEFAULT 'UNPAID' |
| payment_date | DATE | — |

4. Relationship Summary

The table below lists every relationship in the schema, its cardinality, the foreign key that implements it, and the business rule it enforces.

| Parent Table | Child Table | Cardinality | Foreign Key |
| --- | --- | --- | --- |
| CATEGORY | BOOK | 1 : N | book.category_id -> category.category_id |
| PUBLISHER | BOOK | 1 : N | book.publisher_id -> publisher.publisher_id |
| BOOK | BOOK_AUTHOR | 1 : N | book_author.book_id -> book.book_id |
| AUTHOR | BOOK_AUTHOR | 1 : N | book_author.author_id -> author.author_id |
| USER_ROLE | LIB_USER | 1 : N | lib_user.role_id -> user_role.role_id |
| LIB_USER | MEMBER | 1 : 1 (optional) | member.user_id -> lib_user.user_id |
| MEMBER | BOOK_ISSUE | 1 : N | book_issue.member_id -> member.member_id |
| BOOK | BOOK_ISSUE | 1 : N | book_issue.book_id -> book.book_id |
| BOOK_ISSUE | BOOK_RETURN | 1 : 1 | book_return.issue_id -> book_issue.issue_id |
| BOOK_RETURN | FINE | 1 : 1 (optional) | fine.return_id -> book_return.return_id |

In words, each relationship's purpose:

A category groups many books; each book belongs to one category.

A publisher publishes many books; each book has one publisher.

Resolves BOOK M:N AUTHOR together with the next row.

A book can have many authors and an author can write many books.

A role (e.g. Librarian) is assigned to many user accounts.

A member may optionally have one login account.

A member can issue many books over time; each issue belongs to one member.

A book title can be issued many times (to different members/dates); each issue record is for one book.

Each issue transaction has at most one matching return.

A return generates a fine only if the book was returned late.

5. Constraint Types Used in This Design

| Constraint | Constraint | Purpose | Example from the Library Schema |
| --- | --- | --- | --- |
| PRIMARY KEY | PRIMARY KEY | Uniquely identifies every row in a table; cannot be NULL. | book_id in BOOK |
| FOREIGN KEY | FOREIGN KEY | Enforces referential integrity between a child and parent table. | book_issue.member_id -> member.member_id |
| UNIQUE | UNIQUE | Ensures no two rows share the same value in a column, even though it is not the primary key. | book.isbn |
| NOT NULL | NOT NULL | Ensures a column must always hold a value. | member.email |
| CHECK | CHECK | Restricts a column's values to a valid set or range. | membership_type IN ('STUDENT','FACULTY') |
| DEFAULT | DEFAULT | Supplies an automatic value when none is given. | book_issue.issue_date DEFAULT SYSDATE |
| Composite PRIMARY KEY | Composite PRIMARY KEY | Combines two or more columns to form a unique identifier — used for junction tables. | BOOK_AUTHOR (book_id, author_id) |
|  |  |  |  |
| A recurring viva question: "Where does the foreign key go in a 1:N relationship?" — Always on the "many" side (e.g. category_id sits in BOOK, not in CATEGORY). For M:N relationships, remember the junction table's primary key is usually the two foreign keys together (a composite key) — you should be able to name BOOK_AUTHOR as the example. | A recurring viva question: "Where does the foreign key go in a 1:N relationship?" — Always on the "many" side (e.g. category_id sits in BOOK, not in CATEGORY). For M:N relationships, remember the junction table's primary key is usually the two foreign keys together (a composite key) — you should be able to name BOOK_AUTHOR as the example. | A recurring viva question: "Where does the foreign key go in a 1:N relationship?" — Always on the "many" side (e.g. category_id sits in BOOK, not in CATEGORY). For M:N relationships, remember the junction table's primary key is usually the two foreign keys together (a composite key) — you should be able to name BOOK_AUTHOR as the example. | A recurring viva question: "Where does the foreign key go in a 1:N relationship?" — Always on the "many" side (e.g. category_id sits in BOOK, not in CATEGORY). For M:N relationships, remember the junction table's primary key is usually the two foreign keys together (a composite key) — you should be able to name BOOK_AUTHOR as the example. |
| Before Week 4, sketch this schema as an ER/relational diagram on paper or in a tool (e.g. draw.io), drawing an arrow from each foreign key to the primary key it references. This diagram becomes your reference for writing the CREATE TABLE statements next week. | Before Week 4, sketch this schema as an ER/relational diagram on paper or in a tool (e.g. draw.io), drawing an arrow from each foreign key to the primary key it references. This diagram becomes your reference for writing the CREATE TABLE statements next week. | Before Week 4, sketch this schema as an ER/relational diagram on paper or in a tool (e.g. draw.io), drawing an arrow from each foreign key to the primary key it references. This diagram becomes your reference for writing the CREATE TABLE statements next week. | Before Week 4, sketch this schema as an ER/relational diagram on paper or in a tool (e.g. draw.io), drawing an arrow from each foreign key to the primary key it references. This diagram becomes your reference for writing the CREATE TABLE statements next week. |

Summary

This week we translated the ER-level understanding of the Online Library Management System into a concrete relational schema: eleven tables, each with a defined primary key; foreign keys implementing every 1:1, 1:N, and M:N relationship identified in the requirements; and constraints (UNIQUE, NOT NULL, CHECK, DEFAULT) that encode the business rules directly into the database structure. This schema is the blueprint we will now implement in Oracle using SQL DDL statements.
