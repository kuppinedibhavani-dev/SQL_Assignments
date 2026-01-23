Database Relationships
1. Definition of a Database Relationship
A.A database relationship describes how two or more tables in a relational database are connected.
These relationships are created using primary keys (PK) and foreign keys (FK) to ensure data is logically linked, consistent, and efficiently retrievable.
=>Relationships help reduce data duplication and maintain data integrity.

2. Types of Database Relationships
A.There are three major types:
  =>One-to-One (1:1)
  =>One-to-Many (1:N)
  =>Many-to-Many (M:N)
Each is explained below with clear e-commerce examples and diagrams.
✅ A. One-to-One (1:1 Relationship)
Definition:
   One record in Table A is linked to exactly one record in Table B.
     =>Use Case in E-Commerce
     .User Profile ↔ User Login Credentials
    .Each user has one login credential record.
    .Each login credential belongs to only one user.
Diagram:
![alt text](<One on one.png>)

Why Used?
  **To store sensitive data separately (like passwords).
  **Helps increase security and modularity.

✅ B. One-to-Many (1:N Relationship)
Definition:
    One record in Table A can be associated with multiple records in Table B.
    =>Use Case in E-Commerce
       .Category ↔ Products
        .One category can contain many products.
        .But each product belongs to only one category.
Diagram:
 ![alt text](<One to many.png>)
More E-Commerce Examples:
   *Customer → Orders
   *Order → Order Items
   *Seller → Products
This is the most commonly used relationship in e-commerce platforms.

✅ C. Many-to-Many (M:N Relationship)
Definition:
    Multiple records in Table A relate to multiple records in Table B.
     =>Use Case in E-Commerce
        .Products ↔ Tags
        .A product can have multiple tags.
        .A tag can belong to multiple products.
Diagram:
 This requires a junction table.
 ![alt text](<MAny to many.png>)
 More E-Commerce Examples
   *Order ↔ Products (through OrderItems)
   *Customer ↔ Wishlist Products
   *Product ↔ Discount Campaigns

Conclusion:
  Database relationships are essential in designing well-structured, scalable e-commerce platforms. They help ensure:
     =>Clean data organization
     =>Efficient queries
     =>Consistent data integrity
     =>Smooth functionality of product listings, customer accounts, orders, etc.
These relationships form the backbone of every major e-commerce database system.