#paper-1 #DBMS #unit-4 #ai 

# Lesson 3: ER-to-Relational Mapping

## 1. What is ER-to-Relational Mapping?

It is the process of converting an Entity-Relationship (ER) diagram into relational tables.

In simple words:

- ER model represents the database conceptually.
- Relational model represents the database using tables.
- ER-to-relational mapping converts the conceptual design into tables.

## 2. Mapping rules

### Rule 1: Strong entity → Table

Every strong entity becomes a separate table.

ER entity:

**STUDENT**

Entity

**Relational table**

| Student_ID (PK) | Name | Address   |
| --------------- | ---- | --------- |
| 101             | Ram  | Kathmandu |
| 102             | Sita | Pokhara   |

The entity's attributes become table columns, and its key becomes the primary key.

### Rule 2: Composite attributes → Simple columns

Suppose a student has a composite attribute called `Name`, consisting of:

- First_Name
- Middle_Name
- Last_Name

Instead of storing the whole composite attribute as one column, store its components separately.

| Student_ID | First_Name | Middle_Name | Last_Name |
| ---------- | ---------- | ----------- | --------- |
| 101        | Ram        | Bahadur     | Sharma    |

### Rule 3: Multivalued attributes → Separate table

Suppose one student can have multiple phone numbers.

We should not store multiple phone numbers in one column.

Instead:

**STUDENT**

| Student_ID (PK) | Name |
| --------------- | ---- |
| 101             | Ram  |
| 102             | Sita |

**STUDENT_PHONE**

| Student_ID (FK) | Phone_Number |
| --------------- | ------------ |
| 101             | 9841000000   |
| 101             | 9818000000   |
| 102             | 9800000000   |

Here, `Student_ID` and `Phone_Number` can together form the primary key of `STUDENT_PHONE`.

### Rule 4: One-to-One (1:1) relationship

Suppose one person has one passport, and one passport belongs to one person.

We can place a foreign key in either table, preferably in the table with total participation.

Example:

**PERSON**

| Person_ID (PK) | Name |
| -------------- | ---- |
| 1              | Ram  |

**PASSPORT**

| Passport_ID (PK) | Person_ID (FK, UNIQUE) |
| ---------------- | ---------------------- |
| P101             | 1                      |

The `UNIQUE` constraint ensures that the same person is not assigned to multiple passports through this relationship.

### Rule 5: One-to-Many (1:N) relationship

Suppose one department has many employees, but each employee belongs to one department.

**DEPARTMENT**

### 1 → N

One-to-many

**EMPLOYEE**

> [!note]+ The foreign key goes on the many side.



**DEPARTMENT**

| Dept_ID (PK) | Dept_Name |
| ------------ | --------- |
| D01          | IT        |
| D02          | HR        |

**EMPLOYEE**

| Emp_ID (PK) | Emp_Name | Dept_ID (FK) |
| ----------- | -------- | ------------ |
| E01         | Ram      | D01          |
| E02         | Sita     | D01          |
| E03         | Hari     | D02          |

**Remember:** In a 1:N relationship, the primary key of the one-side table becomes a foreign key in the many-side table.

### Rule 6: Many-to-Many (M:N) relationship

Suppose students can enroll in multiple courses, and each course can have multiple students.

We create a separate junction table.

**STUDENT**

| Student_ID (PK) | Name |
| --------------- | ---- |
| 101             | Ram  |
| 102             | Sita |

**COURSE**

| Course_ID (PK) | Course_Name |
| -------------- | ----------- |
| C01            | DBMS        |
| C02            | Networking  |

**ENROLLMENT**

| Student_ID (FK) | Course_ID (FK) |
| --------------- | -------------- |
| 101             | C01            |
| 101             | C02            |
| 102             | C01            |

The combination `(Student_ID, Course_ID)` is the composite primary key.

## 3. Summary of ER mapping rules

| ER component          | Relational mapping                                   |
| --------------------- | ---------------------------------------------------- |
| Strong entity         | Separate table                                       |
| Simple attribute      | Column                                               |
| Composite attribute   | Components become columns                            |
| Multivalued attribute | Separate table                                       |
| Derived attribute     | Usually calculated when needed                       |
| 1:1 relationship      | Foreign key in either table                          |
| 1:N relationship      | Foreign key on N side                                |
| M:N relationship      | Separate junction table                              |
| Weak entity           | Table containing owner's primary key and partial key |

## 4. Integrity Constraints

Now let's understand another important DBMS concept.

**Integrity constraints** are rules applied to a database to maintain the accuracy, validity, and consistency of data.

For example:

- A student must have a unique student ID.
- A student cannot have a negative age.
- An employee cannot reference a department that does not exist.

There are several important types.

### **A. Domain constraint**

Ensures that an attribute contains values from a valid domain.

Example:

```
Age INT CHECK (Age >= 0)
```

Age must be an integer and cannot be negative.

### **B. Key constraint**

Ensures that key values uniquely identify records.

Example:

```
Student_ID INT PRIMARY KEY
```

No two students can have the same Student_ID, and it cannot be NULL.

### **C. Entity integrity constraint**

States that a primary key cannot contain NULL values.

Why?

Because every row must be uniquely identifiable.

### **D. Referential integrity constraint**

Ensures that a foreign key refers to an existing primary key (or another eligible unique key) in the referenced table, unless NULL is permitted.

Example:

```sql
CREATE TABLE Department (
    Dept_ID INT PRIMARY KEY,
    Dept_Name VARCHAR(50)
);

CREATE TABLE Employee (
    Emp_ID INT PRIMARY KEY,
    Emp_Name VARCHAR(50),
    Dept_ID INT,
    FOREIGN KEY (Dept_ID)
        REFERENCES Department(Dept_ID)
);
```

An employee cannot reference a department ID that does not exist in the Department table.

### **E. User-defined constraints**

Rules defined according to application requirements.

Example:

```
Salary DECIMAL(10,2)
CHECK (Salary > 0)
```

## **5. Important SQL constraints**

| Constraint  | Purpose                                      |
| ----------- | -------------------------------------------- |
| PRIMARY KEY | Uniquely identifies each row; cannot be NULL |
| FOREIGN KEY | Maintains referential integrity              |
| UNIQUE      | Prevents duplicate values                    |
| NOT NULL    | Prevents NULL values                         |
| CHECK       | Enforces a specified condition               |
| DEFAULT     | Supplies a default value                     |

Example:

```
CREATE TABLE Student (
    Student_ID INT PRIMARY KEY,
    Name VARCHAR(50) NOT NULL,
    Email VARCHAR(100) UNIQUE,
    Age INT CHECK (Age >= 16),
    City VARCHAR(50) DEFAULT 'Kathmandu'
);
```

## **6. Exam-ready 5-mark answer**

**Q. Explain integrity constraints in DBMS.**

Integrity constraints are rules imposed on a database to ensure the accuracy, validity, and consistency of stored data. They prevent invalid data from being inserted, updated, or deleted.

The major types of integrity constraints are:

1. **Domain Constraint:** Ensures that attribute values belong to a predefined domain, such as age being a positive integer.
2. **Key Constraint:** Ensures that key attributes uniquely identify each record.
3. **Entity Integrity:** Specifies that primary key values cannot be NULL.
4. **Referential Integrity:** Ensures that a foreign key refers to an existing record in the referenced table.
5. **User-defined Constraint:** Enforces business-specific rules using conditions such as CHECK.

Thus, integrity constraints maintain database consistency and reliability.

## **7. Test yourself**

Try these six questions without looking at the notes.

**Lesson 3 quiz**

6/6 answered

**Q1. In a 1:N relationship, where is the foreign key placed?**

A. On the one side

B. On the many side

C. In both tables

D. No foreign key is needed

**Correct**

The primary key of the one-side table is stored as a foreign key on the many side.

**Q2. How is an M:N relationship represented in a relational database?**

A. By removing one entity

B. By placing a foreign key in either table only

C. By creating a separate junction table

D. By merging both entities

**Correct**

A junction table stores the foreign keys of both participating entities.

**Q3. How is a multivalued attribute generally mapped?**

A. As a separate table

B. As a primary key

C. As a derived attribute

D. It is always ignored

**Correct**

A separate table stores the owner key and each individual attribute value.

**Q4. Which constraint ensures that a primary key cannot be NULL?**

A. Domain constraint

B. Entity integrity

C. Referential integrity

D. User-defined constraint

**Correct**

Entity integrity requires every primary key value to be non-NULL.

**Q5. Which constraint prevents a foreign key from referring to a nonexistent referenced record?**

A. UNIQUE

B. CHECK

C. Referential integrity

D. DEFAULT

**Correct answer: C**

Referential integrity ensures valid references between related tables.

**Q6. Which SQL constraint prevents duplicate values in a column?**

A. DEFAULT

B. CHECK

C. NOT NULL

D. UNIQUE

**Correct**

UNIQUE prevents duplicate values; a primary key also enforces uniqueness and non-NULL values.

# Next Lesson
**Next lesson:** Functional Dependencies (FDs) — the foundation of database normalization. We'll learn how to identify dependencies and then move into 1NF, 2NF, 3NF, BCNF and 4NF.