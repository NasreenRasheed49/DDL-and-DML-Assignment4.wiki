Q= what is DDL and DML

Data Definition Language (DDL) statements are used to define the database structure or schema. For example DDL commands can be used to add, remove, or modify tables within in a database. A DDL may also define other types of data such as XML

Some examples:

CREATE - to create objects in the database.

ALTER - alters the structure of the database.

DROP - delete objects from the database.

TRUNCATE - remove all records from a table, including all spaces allocated for the records are removed.

COMMENT - add comments to the data dictionary.

RENAME - rename an object.

Data Manipulation Language (DML)statements are used for managing data within schema objects. DML is family of computer language including commands permitted user to manipulate data in data base . This manipulation involves inserting data into database tables, retrieving existing data, deleting data from existing tables and modifying existing data.

Some examples:

SELECT retrieve data from the database.

INSERT insert data into a table UPDATE - updates existing data within a table.

DELETE deletes all records from a table, the space for the records remain.

MERGE UPSERT operation (insert or update).

CALL call a PL/SQL or Java subprogram.

EXPLAIN PLAN - explain access path to data.

LOCK TABLE - control concurrency.

Q: Differences between DDL and DML.

*DDL Vs DML*

Data Manipulation Language (also known as DML) is a family of computer languages. They are used by computer programs, and/or database users, to manipulate data in a database that is, insert, delete and update this data in the database.

The most popular form of DML is the Structured Query Language (or SQL). This is a language used for databases, and is designed specifically for managing data in relational database management systems (or RDBMS). There are also other forms in which DML is used, for instance IM S/DLI, CODASYL databases (IDMS, for example), and a few others. DML comprises of SQL data change statements, meaning that stored data is modified, but the schema or database objects remain the same. The functional capability of the DML is organised by the initial word in a statement. This word is most generally a verb – giving the page a specific action to fulfill. There are four specific verbs that initiate an action: SELECT…INTO, INSERT, UPDATE, and DELETE. DMLs are quite various. They have different functions and capabilities between database vendors. There are only two DML languages, however: Procedural and Declarative. While there are multiple standards established for SQL, most vendors provide their own extensions to the standard without implementing it entirely.

Data Definition Language is a computer language used to define data structures as its namesake suggests. It first made its appearance in the CODASYL database model (a model pertaining to the information technology industry.

The DDL is used mainly to create that is to make a new database, table, index or stored query. A CREATE statement in SQL literally creates an object inside any RDBMS. As such, the types of objects able to be created are completely dependent on which RDBMS is currently in use. Most RDBMS support the table, index, user and synonym and database creation. In some cases, a system will allow the CREATE command and other DDL commands inside a specific transaction. This means that these functions are capable of being rolled back. The most common CREATE command is the CREATE TABLE command.

*DML *is a grouping of computer languages used by computer programs to manipulate data in a database;

DDL is a computer language used specifically to define data structures. The most popular form of DML is SQL, and is comprised of various change statements; DDL mainly uses the CREATE command.

Q= Define Data types in SQL?

The following is a list of data types available in MySQL, which includes string, numeric, date/time, and LOB data types.

*STRING DATATYPES*

The following are the String Data types in MySQL:

• CHAR

• VAR CHAR

• TINY TEXT

• TEXT

• MEDIUM TEXT

• LONG TEXT

• BINARY

• VAR BINARY

DATE/TIME DATATYPES

The following are the Date/Time Data types in MySQL:

• DATE

• DATE TIME

• TIME STAMP

• TIME

• YEAR

NUMERIC DATATYPES

The following are the Numeric Data types in MySQL:

• BIT

• TINY INT

• SMALL INT

• MEDIUM INT

• INT

• INTEGER

• BIG INT

• DECIMAL

• DEC

• NUMERIC

• FIXED

• FLOAT

• DOUBLE

• DOUBLE PRECISION

• REAL

(LOB) DATATYPES

The following are the LOB Data types in MySQL:

• TINY BLOB

• BLOB

• MEDIUM BLOB

• LONG TEXT
