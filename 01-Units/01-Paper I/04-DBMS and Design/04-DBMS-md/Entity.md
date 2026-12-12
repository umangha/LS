#paper-1 #DBMS #unit-4 

- It represents a real-world object, concept or thing about which data is stored in a database. 
- It act as a building block of a database. 
- Tables in relational database represent these entities.

**Example of entities:**

- Real-World Objects: Person, Car, Employee etc.
- Concepts: Course, Event, Reservation etc.
- Things: Product, Document, Device etc.

> [!abstract] **[Little more on the real world obj-concepts-things](Little%20more%20on%20the%20real%20world%20obj-concepts-things.md)**


# Entity Set
- Collection of similar entities of the same type.
## For example:
- Entity Type: STUDENT
- Entity Set: All students stored in the college database.
- Entity Instances: Ram, Shyam, Hari.

### Think of it like this:
- Student = Category (Entity Type)
- Ram = One individual student (Entity Instance)
- Ram, Shyam, Hari together = Entity Set
![](../../../../Attachments/Entity%20Set.png)

## One-line definition: 
An entity instance is a particular individual occurrence of an entity type that can be uniquely identified.



# Types of Entity
## Strong Entity
- Has a *primary key*
- Can uniquely identify each instance of the entity set


## Weak Entity
- Has no primary key but a *partial key*
- Participation of weak entity type is always total. ❓
- Associated with the strong entity using a diamond.
- **Cannot identity its own attributes alone**



## ER Diagram
![](../../../../Attachments/Entity-Strong%20and%20Weak.png)


# --- AI
# **Strong Entity and Weak Entity in ER Model**

In an ER model, entities are classified into two major types based on whether they can be uniquely identified independently or depend on another entity.

## **1. Strong Entity**

A **Strong Entity** is an entity that has its own primary key and can be uniquely identified independently of other entities.

In simple words:

**A strong entity can exist and be identified on its own.**

Example: STUDENT

| Student_ID (PK) | Name  | Age |
| --------------- | ----- | --- |
| 101             | Ram   | 22  |
| 102             | Shyam | 23  |
| 103             | Hari  | 21  |

Here:

- Student is a strong entity.
- Student_ID uniquely identifies each student.
- It does not depend on another entity for its identification.

**ER Diagram Symbol:** Rectangle (single border).

Single rectangle

Strong entity representation

## **2. Weak Entity**

A **Weak Entity** is an entity that does not have its own complete primary key and depends on a strong entity for its identification.

In simple words:

**A weak entity cannot be uniquely identified by itself; it needs the key of another entity (owner entity).**

Example: EMPLOYEE and DEPENDENT

Suppose a company maintains records of employees and their dependents (family members).

An employee may have multiple dependents.

| Employee_ID | Employee_Name |
| ----------- | ------------- |
| E101        | Ram           |
| E102        | Shyam         |

Dependent records:

| Employee_ID | Dependent_Name | Relationship |
| ----------- | -------------- | ------------ |
| E101        | Sita           | Wife         |
| E101        | Hari           | Son          |
| E102        | Gita           | Wife         |

Notice something important:

- Dependent_Name alone may not uniquely identify a dependent.
- Multiple employees can have dependents with the same name.
- Therefore, we need Employee_ID along with Dependent_Name (assuming names are unique within each employee's dependents).

The combination can identify a dependent.

Here:

- Employee = Strong Entity.
- Dependent = Weak Entity.
- Employee_ID = Owner entity's primary key.
- Dependent_Name = Partial key (discriminator).

The weak entity depends on Employee for identification.

**ER Diagram Symbols:**

- Weak entity = Double rectangle.
- Identifying relationship = Double diamond.
- Partial key = Dashed underline.

**Weak Entity Representation (Conceptual)**

Double rectangle

Illustrative identifying relationship between the strong and weak entities.

## **3. Difference Between Strong and Weak Entities**

| Strong Entity                                         | Weak Entity                                      |
| ----------------------------------------------------- | ------------------------------------------------ |
| Has its own primary key.                              | Does not have a complete primary key of its own. |
| Can be identified independently.                      | Depends on an owner entity for identification.   |
| Does not depend on another entity for identification. | Depends on a strong entity.                      |
| Represented by a single rectangle.                    | Represented by a double rectangle.               |
| Has a primary key.                                    | Has a partial key.                               |
| Example: Employee                                     | Example: Dependent                               |

## **4. Important Terms Related to Weak Entities**

These three terms are important for exams.

**A. Owner Entity**

The strong entity on which a weak entity depends for identification.

Example: Employee is the owner entity of Dependent.

**B. Partial Key (Discriminator)**

An attribute that can distinguish weak entity instances belonging to the same owner entity.

Example: Dependent_Name distinguishes dependents belonging to the same employee (assuming no duplicate names within that employee's records).

**C. Identifying Relationship**

The relationship that connects a weak entity to its owner entity.

Example: Employee HAS Dependent.

It is represented by a double diamond in Chen notation.

## **5. Test Your Understanding**

**Quick MCQ practice**

0/4 answered

**1. Which entity has its own primary key?**

Strong Entity

Weak Entity



**2. What symbol represents a weak entity?**

Single rectangle

Double rectangle

Double oval



**3. What is a partial key?**

A complete primary key

An attribute that distinguishes weak entities under the same owner

A foreign key only



**4. What connects a weak entity to its owner entity?**

Identifying relationship

Derived attribute

Composite attribute



Check answers

**Exam tip:** Remember this simple distinction:

- Strong Entity → Own primary key → Single rectangle.
- Weak Entity → Depends on owner entity → Double rectangle.

One additional point: A weak entity normally has total participation in its identifying relationship because it cannot be identified without its owner entity.