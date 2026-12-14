#paper-1 #DBMS #unit-4 

# Full ER diagram example — Banking database

Suppose we want to design a simple database for a bank.

## We identify three entities:
- CUSTOMER
- ACCOUNT
- BRANCH


## Their relationships:
- A customer owns an account.
- A branch maintains accounts.


## A simplified conceptual diagram:
```md
+------------+       +-----------+       +----------+
|  CUSTOMER  |       |  ACCOUNT  |       |  BRANCH  |
+------------+       +-----------+       +----------+
| Customer_ID|       | Account_ID|       | Branch_ID|
| Name       |       | Type      |       | Name     |
| Address    |       | Balance   |       | Location |
| Phone      |       +-----------+       +----------+
+------------+              ^                  ^
       |                    |                  |
       +------ OWNS --------+                  |
                            +---- MAINTAINED --+
```

==Important:== An ER diagram is a design representation. It is not itself an SQL database. We use the design to create tables and relationships in a DBMS.


# Another Example - ER to DB

```md
Converted relational structure

STUDENT
----------------
Student_ID (PK)
Name
Address


ENROLLMENT
-------------------
Student_ID (PK, FK)
Course_ID (PK, FK)
Enrolment_Date


COURSE
------------
Course_ID (PK)
Course_Name
Credit_Hours
```

**Here:**
- *STUDENT* stores student information.
- *COURSE* stores course information.
- *ENROLLMENT* connects students and courses.
- *Student_ID and Course_ID* together form a *composite primary key* in *ENROLLMENT*.
- Both are also *foreign keys* referencing their respective tables.

```sql
CREATE TABLE Student (
    Student_ID INT PRIMARY KEY,
    Name VARCHAR(100),
    Address VARCHAR(200)
);

CREATE TABLE Course (
    Course_ID INT PRIMARY KEY,
    Course_Name VARCHAR(100)
);

CREATE TABLE Enrollment (
    Student_ID INT,
    Course_ID INT,
    Enrolment_Date DATE,

    PRIMARY KEY (Student_ID, Course_ID),

    FOREIGN KEY (Student_ID)
        REFERENCES Student(Student_ID),

    FOREIGN KEY (Course_ID)
        REFERENCES Course(Course_ID)
);
```

> [!info]+ Note
> A many-to-many relationship is generally converted into an associative (junction) table containing foreign keys referencing the participating entities.

