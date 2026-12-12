---
tags:
  - "#DBMS"
  - "#paper-1"
  - "#unit-4"
---
In database design, **functional requirements** and **data requirements** describe two different things we need to *understand* before designing a database.

Let's understand them with a simple example of a **College Management System**.

## **1. Functional Requirements (What the system should DO)**

Functional requirements describe the operations, features, and tasks that the application must perform.

In simple words:

**What should users be able to do with the system?**

Examples for a College Management System:

- Students should be able to register.
- Students should be able to enroll in courses.
- Teachers should be able to record attendance.
- Administrators should be able to add or remove students.
- Students should be able to view their exam results.
- Teachers should be able to update marks.

These requirements describe the system's functionality.

## **2. Data Requirements (What information the system should STORE)**

Data requirements describe what information needs to be stored, maintained, and managed in the database.

In simple words:

**What information does the system need to remember?**

Examples for a College Management System:

- Student information (Student ID, name, address, email).
- Teacher information (Teacher ID, name, department).
- Course information (Course ID, course name, credit hours).
- Attendance records (Student ID, date, attendance status).
- Exam results (Student ID, subject, marks).

These requirements help us identify entities, attributes, and relationships when creating an ER model.

## **3. Difference between Functional and Data Requirements**

| Functional Requirements             | Data Requirements                            |
| ----------------------------------- | -------------------------------------------- |
| Describe what the system does.      | Describe what information the system stores. |
| Focus on operations and activities. | Focus on information and records.            |
| Add a student.                      | Student ID, name, address.                   |
| Enroll a student in a course.       | Student ID, Course ID, enrollment date.      |
| Record attendance.                  | Student ID, date, attendance status.         |
| Generate student results.           | Student ID, subject, marks, grade.           |

## **4. How are they connected to the ER Model?**

This is the most important part for understanding database design.

Let's take this requirement:

"A college system should allow students to enroll in courses."

**Step 1: Functional requirement**

The system must allow students to enroll in courses.

**Step 2: Data requirement**

We need to store:

- Student ID
- Student Name
- Course ID
- Course Name
- Enrollment Date

**Step 3: ER Model**

We identify the entities and their relationship:

## **College Enrollment ER Model**

![](../../../../Attachments/Functional%20Requirement%20and%20Data%20Requirement-%20CLG%20ER%20MODEL.png)

One student can enroll in multiple courses, and one course can have multiple students.

Notice how the functional requirement helped us understand what the system should do, while the data requirements helped us identify what information needs to be represented in the ER model.

## **5. Remember this for your exam**

- **Functional Requirements:** Specify the operations and services that a database application must provide.
- **Data Requirements:** Specify the data items, attributes, relationships, and constraints that must be stored and maintained in the database.

**Easy way to remember:**

- Functional = What should the system DO?
- Data = What should the system STORE?

**Connection:** Functional and data requirements are gathered first. They provide the foundation for developing the conceptual database design using the ER model.