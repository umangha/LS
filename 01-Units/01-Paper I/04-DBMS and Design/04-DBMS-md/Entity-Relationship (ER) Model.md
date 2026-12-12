#paper-1 #DBMS #unit-4 #ER-Model


- The Entity-Relationship Model (ER Model) is a *conceptual model* for designing a database. 

- This model represents the *logical structure* of a database, including entities, their attributes, and relationships between them.

- The **BLUEPRINT** of the database.

### Three Basic Building Block

#### **[Entity](Entity)**
- An object that is stored as data. 
- Real-world object or concept which we want to store information.
- E.g: Student, Course, Employee, Customer, Account, Branch

```md
-> Represented as a RECTANGLE

+-------------+
|  CUSTOMER   |
+-------------+
```


#### **Attribute:** 
- Properties that describe an entity. 
- E.g: StudentID, CourseName,  EmployeeEmail, Name, Address, Phone
- [Types of Attributes](Types%20of%20Attributes)

```md
-> An attribute is represented by an oval.


                  (Name)
                    |
(Customer_ID) — [CUSTOMER] — (Address)
                    |
                 (Phone)
```

![](../../../../Attachments/4.9%20Relational%20Database%20Design-ER%20Attribute.png)

#### **Relationship:** 
- A connection between entities, how 2 or more entities are associated with each other.
- [Cardinality-Degree of Relationship-Participation Constraint](Cardinality-Degree%20of%20Relationship-Participation%20Constraint.md)

For example:
- A customer owns an account.
- An employee works in a branch.
- A student enrols in a course.
- A teacher teaches a subject.


```md

-> Relationship is represented as Diamond

+----------+       /-------\       +---------+
| CUSTOMER | -----<  OWNS   >----- | ACCOUNT |
+----------+       \-------/       +---------+

```


#### Overview of All types

![](../../../../Attachments/4.9%20Relational%20Database%20Design-ER%20MODEL%20types.png)


#### Symbols in ER Diagram

![](../../../../Attachments/4.9%20Relational%20Database%20Design-%20ER%20Symbols.png)




### Que?
- [Functional Requirement and Data Requirement](Functional%20Requirement%20and%20Data%20Requirement)
- Schema- Entity Type








## References
- [ER Model - YT](https://youtu.be/gbVev8RuZLg)
- [ER Model - Geeks](https://www.geeksforgeeks.org/dbms/introduction-of-er-model/)