---
tags:
  - DBMS
  - paper-1
  - unit-4
  - keys
---
# 1. What is a Key?
A key is an *attribute or a set of attributes* used to **uniquely** identify an *entity instance in an entity set.*

In simple words, a key helps us identify one particular record uniquely.

**Example: Student Entity**

| Student_ID | Name  | Age | Address   |
| ---------- | ----- | --- | --------- |
| 101        | Ram   | 22  | Kathmandu |
| 102        | Shyam | 23  | Pokhara   |
| 103        | Hari  | 21  | Lalitpur  |

Here, `Student_ID` uniquely identifies each student.

- Two students may have the same name.
- Two students may have the same age.
- But each student has a unique Student_ID.

Therefore, `Student_ID` is a key.

## --
## 2. Types of Keys

There are several important types of keys in DBMS.

### A. Super Key

A **super key** is an attribute or combination of attributes that can uniquely identify each record in a table.

Example:

| Student_ID | Name  | Email            |
| ---------- | ----- | ---------------- |
| 101        | Ram   | ram\@gmail.com   |
| 102        | Shyam | shyam\@gmail.com |

Possible super keys:

- Student_ID
- Email
- Student_ID + Name
- Student_ID + Email
- Student_ID + Name + Email

All these combinations uniquely identify a student.

**Important:** A super key may contain unnecessary attributes.

### **B. Candidate Key**

A **candidate key** is a minimal super key that uniquely identifies each record.

Minimal means no unnecessary attributes are included.

From the previous example:

```
- Student_ID
- Email
```

Both are candidate keys, assuming both are unique and non-null.

But `Student_ID + Name` is not a candidate key because Student_ID alone is sufficient.

### **C. Primary Key**

A **primary key** is the candidate key selected to uniquely identify each record in a table.

For example:

We have two candidate keys:

- Student_ID
- Email

We choose Student_ID as the primary key.

**Properties:**

- Must be unique.
- Cannot contain NULL values.
- Only one primary key constraint is selected per table (it can consist of multiple columns).

### **D. Alternate Key**

Candidate keys that are not selected as the primary key are called alternate keys.

Example:

- Student_ID → Primary Key
- Email → Alternate Key

### **E. Foreign Key**

A **foreign key** is an attribute or set of attributes in one table that references a candidate key (commonly the primary key) of another table.

Example:

**Department Table**

| Department_ID (PK) | Department_Name |
| ------------------ | --------------- |
| D01                | IT              |
| D02                | Management      |

**Student Table**

| Student_ID (PK) | Name  | Department_ID (FK) |
| --------------- | ----- | ------------------ |
| 101             | Ram   | D01                |
| 102             | Shyam | D02                |
| 103             | Hari  | D01                |

Here:

- `Department_ID` is the primary key in Department.
- `Department_ID` is the foreign key in Student.
- It connects Student with Department.

### **F. Composite Key**

A **composite key** is a key consisting of two or more attributes that together uniquely identify a record.

Example: Enrollment table.

| Student_ID | Course_ID | Semester |
| ---------- | --------- | -------- |
| 101        | C01       | First    |
| 101        | C02       | First    |
| 102        | C01       | First    |

Suppose a student can enroll in a course only once.

Then:

`Student_ID + Course_ID` together uniquely identify each enrollment.

Neither attribute alone is sufficient.

## **3. Relationship between different keys**

**SUPER KEY**

All attribute combinations that uniquely identify records

**CANDIDATE KEY**

Minimal super keys

**PRIMARY KEY**

One candidate key selected

Other candidate keys not selected are alternate keys.

## **4. Summary table**

| Key           | Meaning                                                     |
| ------------- | ----------------------------------------------------------- |
| Super Key     | Uniquely identifies a record; may contain extra attributes. |
| Candidate Key | Minimal super key.                                          |
| Primary Key   | Selected candidate key.                                     |
| Alternate Key | Candidate key not selected as primary key.                  |
| Foreign Key   | References a candidate key in another or the same table.    |
| Composite Key | Consists of two or more attributes.                         |

**Important:** These are not all mutually exclusive categories. For example, a composite key can also be a candidate key or primary key.

## **5. Test your understanding**

**Q1. Which key uniquely identifies a record but may contain unnecessary attributes?**

Candidate Key

Super Key

Foreign Key



**Q2. Which key is a minimal super key?**

Candidate Key

Foreign Key

Alternate Key



**Q3. A candidate key that is not selected as the primary key is called?**

Composite Key

Foreign Key

Alternate Key



**Q4. Which key consists of two or more attributes?**

Primary Key

Composite Key

Foreign Key



**Q5. Student table contains Department_ID referencing the Department table. What is Department_ID in Student?**

Primary Key

Foreign Key

Candidate Key



Check answers

**Next topic:** Weak Entity and Strong Entity in relation to keys, followed by converting ER diagrams into relational tables.