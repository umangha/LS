#paper-1 #DBMS #unit-4 

# Relationship
## Relationship Type
- A Relationship Type represents the association between entity types.
###### Example
![](../../../../Attachments/Cardinality-Degree%20of%20Relationship.png)
- ‘Enrolled in’ is a relationship type that exists between entity type Student and Course.



## 3 Important Things in Relationship
1. [Degree of Relationship](#Degree%20of%20Relationship)  – Unary, Binary, Ternary, N-ary.
2. [Cardinality in ER Model](#Cardinality%20in%20ER%20Model) – 1:1, 1:N, N:1, M:N.
3. Participation constraint – Total participation and Partial participation.



## Relationship Set
- A set of relationships of the same type is known as a relationship set.

###### Example
![](../../../../Attachments/Cardinality-Degree%20of%20Relationship-1.png)
- S1 as enrolled in C2, S2 as enrolled in C1, and S3 as registered in C3.

## --
## Degree of Relationship

### 1. Unary/Recursive Relationship
- There is **only one entity set** participating in the relation.

###### Example
![](../../../../Attachments/Cardinality-Degree%20of%20Relationship-Unary.png)
- One person is married to one person

**Example**: 
```md
An employee supervises another employee.

EMPLOYEE → SUPERVISES → EMPLOYEE
```


### 2. Binary Relationship
- When there are **TWO entities set** participating in a relationship.

###### Example
![](../../../../Attachments/Cardinality-Degree%20of%20Relationship-Binary%20relationship.png)
- Student enrolled in a course

### 3. Ternary Relationship
- **3 Entity Set** are participating in the relationship.

###### Example
![](../../../../Attachments/Cardinality-Degree%20of%20Relationship-ternary%20relationship.png)

**Example:** 
```md
A supplier supplies a product to a project.

SUPPLIER + PRODUCT + PROJECT
```


### 4. N-ary Relationship
- When there are **n entities set participating in a relationship**, the relationship is called an n-ary relationship.

###### Example
![](../../../../Attachments/Cardinality-Degree%20of%20Relationship-n-ary%20relationship.png)


## --
## Cardinality in ER Model
- The maximum number of times an entity of an entity set participates in a relationship set is known as cardinality.
- *how many instances of one entity can be associated with instances of another entity.*

### 1. One-to-One (1:1)
One instance of an entity is associated with at most one instance of another entity, and vice versa.

###### Example
![](../../../../Attachments/Cardinality-Degree%20of%20Relationship-1-1.png)
- One Person One Password *and viceversa*


**Using Sets**
![](../../../../Attachments/Cardinality-Degree%20of%20Relationship-1-1%20in%20sets.png)



### 2. One-to-Many (1:N)
One instance of an entity can be associated with multiple instances of another entity, but each instance of the second entity is associated with at most one instance of the first entity.

###### Example
![](../../../../Attachments/Cardinality-Degree%20of%20Relationship1-M.png)
- A single Surgeon Department can have many Doctors. Therefore, the cardinality of this relationship is 1 to M, meaning one department can have many doctors.

**Example2**
Department and Employee.
- One department can have many employees.
- Each employee belongs to one department.


**Sets**
![](../../../../Attachments/Cardinality-Degree%20of%20Relationship-1-M-sets.png)



### 3. Many-to-One (N:1)
- Multiple instances of one entity can be associated with one instance of another entity.
###### Example
![](../../../../Attachments/Cardinality-Degree%20of%20Relationship-M-1.png)
- Let us assume that multiple surgeries can be performed by one surgeon, but one surgery is performed by only one surgeon. So, the cardinality will be M to 1, meaning that many surgeries can be done by a single surgeon, but each surgery is done by only one surgeon.



**Example2**
Employees and Department.
- Many employees can work in one department.
- Each employee works in one department.
Notice: This is the same relationship as 1:N, viewed from the opposite direction.



**Using Sets**
![](../../../../Attachments/Cardinality-Degree%20of%20Relationship-M-1%20Sets.png)

In this case, each student is taking only 1 course but 1 course has been taken by many students.


### 4. Many-to-Many (M:N)
- Multiple instances of one entity can be associated with multiple instances of another entity.

###### Example
![](../../../../Attachments/Cardinality-Degree%20of%20Relationship-M-N.png)
- Let us assume that an employee can work on multiple projects and each project can have multiple employees working on it. So, the relationship will be many-to-many (M:N), meaning that one employee may be associated with several projects, and one project may involve several employees.

**Example2**
Student and Course.
- One student can enroll in many courses.
- One course can have many students.

**Using Sets**
![](../../../../Attachments/Cardinality-Degree%20of%20Relationship-M-N-1.png)


## --
## Participation Constraint
- Specifies whether each *instance of entity* must participate in a relationship or whether participation is optional.
### Two Types of Participation
1. Total Participation
2. Partial Participation

#### 1. Total Participation(Mandatory Participation)
- Total participation means *every instance of an entity* must participate in at *least one relationship.*
- Each entity in the entity set must participate in the relationship.
- It is represented by a **double line** between the entity and the relationship in an ER diagram.

###### Example
![](../../../../Attachments/Cardinality-Degree%20of%20Relationship-Participation%20Constraint-Total%20Part.png)
- The diagram depicts the **'Enrolled in' relationship** set with **Student Entity** set having *total participation* and **Course Entity** set having *partial participation.*

**Example2**
Assume every employee must belong to a department.
- Every employee must work in a department.
- Therefore, Employee has total participation in the WORKS_FOR relationship.

**Using Sets**
![](../../../../Attachments/Cardinality-Degree%20of%20Relationship-Participation%20Constraint-Total%20Part%20Sets.png)


#### 2. Partial Participation (Optional Participation)
- Partial participation means some instances of an entity may participate in a relationship, while others may not.
- The entity in the entity set may or may NOT participate in the relationship.

###### Example
![](../../../../Attachments/Cardinality-Degree%20of%20Relationship-Participation%20Constraint-Total%20Part.png)
- If some courses are not enrolled by any of the students, the participation in the course will be partial.

**Example2: Employee and Department**
Assume some employees are assigned as department managers, while others are not.
- Some employees manage a department.
- Other employees do not manage any department.
- Therefore, Employee has partial participation in the MANAGES relationship.