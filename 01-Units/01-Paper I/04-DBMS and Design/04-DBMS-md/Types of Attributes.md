---
tags:
  - unit-4
  - DBMS
  - paper-1
---

---
# Types of Attributes

| Attribute Type | Meaning                                                        | Example                   |
| -------------- | -------------------------------------------------------------- | ------------------------- |
| Simple         | Cannot be meaningfully divided                                 | Age                       |
| Composite      | Can be divided into smaller attributes                         | Address                   |
| Single-valued  | Has one value for an entity                                    | Date of Birth             |
| Multivalued    | Can have multiple values                                       | Phone Numbers             |
| Derived        | Calculated from another attribute                              | Age from Date of Birth    |
| Stored         | Value directly stored in db rather then calc from another attr | DOB                       |
| Key            | Uniquely identifies an entity                                  | Customer_ID               |
| Complex        | Composite + Multivalued                                        | Address= Multiple+Divided |

## Simple Attribute
- A value that we treat as one indivisible unit.
- *e.g* - AGE  

## Composite Attribute
- Can be divided into smaller attributes
- *e.g* - Address

```md
      Address
     /   |    \
Street City  Country

```

![](../../../../Attachments/Types%20of%20Attributes-composite%20attr.png)



## Multivalued attribute
- Entity may have more then one value for the attribute **AKA** *can have multiple values*
![](../../../../Attachments/Types%20of%20Attributes-multivalued%20attr.png)


## Derived Attribute
- An attribute whose value can be calculated from another attribute.
- [More Derived Attribute](More%20Derived%20Attribute)
	- Time Dependent and can be derived from other *base attribute* as required


Example:
- Date of Birth: 2000-01-01
- Current date: 2026-12-06
- Age: calculated from Date of Birth
![](../../../../Attachments/Types%20of%20Attributes-derived%20attr.png)


## Stored Attribute
- Information that we actually store in the db not derived from another attribute value.

**Example**
- Quantity and Unit Price (2 and 10)
- Total Price = Quantity $\times$ Unit Price (20)    

**Remember**:
- Stored = Save it.
- Derived = Calculate it.

## Key Attribute
- An attribute that uniquely identifies an entity.
- In a traditional ER diagram, the key attribute is underlined.

![](../../../../Attachments/Types%20of%20Attributes-Key%20Attr.png)

## Complex Attribute

> [!Info] Composite + Multivalued

- An attribute tha has multiple values and each value can be further divided into smaller attributes.

**Example1: Student Address**
Suppose a student can have multiple addresses (permanent address and temporary address).

Each address can be divided into:
- Street
- City
- District
- Country
Here:
1. A student can have multiple addresses (multi-valued).
2. Each address has smaller components (composite).
Therefore, Address is a Complex Attribute.

**Example 2: Employee – Previous Work Experience**
Suppose an employee has worked in multiple companies before joining the current organization.

Each work experience contains:
- Company_Name
- Position
- Start_Date
- End_Date
Here:
1. An employee can have multiple work experiences (Multi-valued).
2. Each work experience can be divided into smaller attributes (Composite).
Therefore, Previous_Work_Experience is a Complex Attribute.

**Example3: DEGREE OF A PERSON-can have multiple**

