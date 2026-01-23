⭐ Schema Design in Relational Databases — Complete Explanation
1️⃣ What is Schema Design? What Does a Database Schema Represent?
A.Schema design is the process of planning how data will be stored, organized, and related inside a relational database (like MySQL, PostgreSQL, SQL Server).
*A database schema represents:
  =>The tables in the database
  =>The columns inside each table
  =>The data types of each column
  =>The constraints (rules) on data
  =>The relationships between tables (1-to-1, 1-to-many, many-to-many)
  **Think of a schema as the blueprint of your database — just like an engineer designs a building plan before construction.

2️⃣ Why Schema Design Is Required Before Writing Backend Code
A.You cannot write correct backend code unless your database structure is clear.
 Why?
   =>The backend needs to know which tables exist
    =>Which columns are available
  =>What data types they hold
  =>What relationships exist between tables
  =>What constraints must be respected
If your schema is unclear:
  =>API endpoints become confusing
  =>Queries become inefficient
  =>You will rewrite code again and again
👉 A good schema avoids confusion and makes backend development smooth and stable.


3️⃣ How Poor Schema Design Impacts Consistency, Maintenance, and Scalability
A.Poor schema design causes several long-term problems:
   🔸 Data inconsistency:
      Example:
       => You store a user's email in 3 different tables.
        =>If the user updates their email → one table changes but another doesn't → inconsistency.
   🔸 Harder maintenance:
       => Bad schema = many bugs.
        =>Your team spends more time fixing issues because relationships are not clear.
    🔸 Poor scalability:
        When the database grows:
           =>Queries become slow
           =>Joins become complex
           =>Storage becomes inefficient
           =>Good schema = fast database even when data becomes large.


4️⃣ Validations in Schema Design & Why Databases Enforce Them
A.Database validations (constraints) are rules enforced on data so that invalid or wrong data cannot be inserted.
   Common Constraints:
         Constraint             Meaning
         NOT NULL          A column must have a value
         UNIQUE           No duplicate values allowed
         PRIMARY KEY      Unique identifier for each row
         FOREIGN KEY      Ensures relationships between tables
         DEFAULT          Adds value automatically when not provided CHECK             Validates a condition (e.g., age > 0)
  =>Why databases enforce validations?
     *To protect data from becoming corrupted
     *To ensure accuracy
     *To keep relationships between tables valid
     *Because backend validation alone is not enough
👉 Backend validation can fail, but database-level validation is guaranteed.



5️⃣ Difference Between a Database Schema and a Database Table
A.(1)Schema:
    =>Represents the structure of the entire database
    =>Includes multiple tables and their relationships
    =>Acts like a blueprint
    Example:
     E-commerce database
  (2)Table:
    =>Represents actual data
    =>Has rows and columns
    =>Stores information about one specific entity
    Example:
     Users, Products, Orders, OrderItems, Payments



6️⃣ Why a Table Should Represent Only One Entity
A.A table should describe one single logical object.
  Examples of entities:
    *User
    *Product
    *Order
    *Payment
If one table stores multiple entities:
    =>Columns become meaningless
    =>Lots of NULL values appear
    =>Queries become slow
    =>Maintenance becomes harder

Example of
❌BAD design:
    id
    user_name
    product_name
    order_date
This mixes users + products + orders → terrible design.
✅️Correct design:
   Users table
   Products table
   Orders table
Each table has a clean purpose.



7️⃣ Why Redundant or Derived Data Should Be Avoided
A.(1)Redundant data = same data stored in multiple places
  (2)Derived data = values that can be calculated from other values
    Problems caused:
       *Inconsistency
       *More storage required
       *Harder updates
       *More bugs
    Examples:
      ❌ Redundant:
            Storing product_price in Orders AND Products table.
            If the price changes → mismatch happens.
      ✔️ Correct:
            Store price only in Products table; Orders table stores price only at purchase time.
      ❌ Derived:
             Storing age in a table when you already have date_of_birth.
             Every year age changes → leads to inconsistency.
      ✔️ Correct:
             Calculate age when needed.



8️⃣ Importance of Choosing Correct Data Types
A.Correct data types make the database:
    =>More efficient
    =>Faster
    =>Safer
    =>Easier to scale
 Examples:
   Example      Good Type       Bad Type
    Age           INT           VARCHAR
    Price     DECIMAL(10,2)      FLOAT (inaccurate for money)
    Email      VARCHAR(255)        TEXT
    Boolean     BOOLEAN         INT/VARCHAR
Using correct data types helps:
    =>Store data efficiently
    =>Reduce storage cost
    =>Improve query performance
    =>Avoid errors
