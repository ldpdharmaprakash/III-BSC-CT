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

