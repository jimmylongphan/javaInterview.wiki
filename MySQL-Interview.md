[50 MySQL Questions] (http://career.guru99.com/top-50-mysql-interview-questions-answers/)

1. What is MySQL?
  - Open source DBMS supported by MySQL AB (supported by Oracle)

2. What are the technical features?
  - client or server system includes
    - multithreaded SQL server support
    - Different backend
    - wide range of API
    - Administrative tools

3. Why is it used?
  - reliable fast, free

4. Heap tables?
  - present in memory and are used for high speed storage on temporary basis.
  - BLOB or TEXT are not allowed
  - comparison are allowed: =, <, >, <=, >=
  - AUTO_INCREMENT not supported
  - Indexes not NULL

5. Default port?
  - 3306

6. Advantages
  - Open source, portable, GUI, command prompt, Query Browser

7. Differentiate FLOAT DOUBLE?
  - Float: 8 place accuracy, 4 bytes
  - Double: 18 place accuracy, 8 bytes

8. CHAR_LENGTH and LENGTH?
  - CHAR_LENGTH: character count
  - LENGTH: byte count

9. How to represent ENUMS and SETs internally?
  - ENUMs and SETs are used to represent powers of two because of storage optimizations

10. usage of ENUMS in MySQL?
  - Enum is a string object used to specify set of predefined values and that can be used during table creation.
    
    `Create table size(name ENUM('Small', 'Medium','Large');`


11. Define REGEXP?
  - REGEXP is a pattern match in which matches pattern anywhere in the search value.

12. Difference between CHAR and VARCHAR?
  - differ in storage and retrieval
  - CHAR column length is fixed to the length that is declared while creating table. 1-255
  - When CHAR values are stored then they are right padded using spaces to specific length. Trailing spaces are removed when CHAR values are retrieved.

13. Give string types available for column?
  - SET
  - BLOB
  - ENUM
  - CHAR
  - TEXT
  - VARCHAR

14. get current version?

    `SELECT VERSION();`

15. Storage engines?

  - Storage engines are called table types and data is stored in files using various techniques.
  - Storage mechanism
  - Locking levels
  - Indexing
  - Capabilities and functions

16. Drivers

  - PHP, jdbc, odbc, c, python, perl, ruby, CAP11PHP, Ado.net5.mxj

17. What does a TIMESTAMP do on UPDATE CURRENT_TIMESTAMP data type?

  