#paper-1 #DBMS #unit-4 

# Relationship
## Relationship Type
- A Relationship Type represents the association between entity types.
###### Example
![](../../../../Attachments/Cardinality-Degree%20of%20Relationship.png)
- ‘Enrolled in’ is a relationship type that exists between entity type Student and Course.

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

