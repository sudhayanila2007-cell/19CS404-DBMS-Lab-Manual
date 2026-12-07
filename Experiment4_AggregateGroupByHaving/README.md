# Experiment 4: Aggregate Functions, Group By and Having Clause

## AIM
To study and implement aggregate functions, GROUP BY, and HAVING clause with suitable examples.

## THEORY

### Aggregate Functions
These perform calculations on a set of values and return a single value.

- **MIN()** – Smallest value  
- **MAX()** – Largest value  
- **COUNT()** – Number of rows  
- **SUM()** – Total of values  
- **AVG()** – Average of values

**Syntax:**
```sql
SELECT AGG_FUNC(column_name) FROM table_name WHERE condition;
```
### GROUP BY
Groups records with the same values in specified columns.
**Syntax:**
```sql
SELECT column_name, AGG_FUNC(column_name)
FROM table_name
GROUP BY column_name;
```
### HAVING
Filters the grouped records based on aggregate conditions.
**Syntax:**
```sql
SELECT column_name, AGG_FUNC(column_name)
FROM table_name
GROUP BY column_name
HAVING condition;
```

**Question 1**
--
How many male and female doctors are there in each medical specialty?

Sample table:Doctors Table



```sql
SELECT Specialty,Gender,COUNT(*) AS TotalDoctors
FROM Doctors
GROUP BY Specialty,Gender
ORDER BY Specialty ASC,Gender ASC;
```

**Output:**

<img width="1198" height="714" alt="image" src="https://github.com/user-attachments/assets/2e7b4491-c650-41a8-963c-cca76f7bf8af" />


**Question 2**
---
How many prescriptions were written by each doctor?

Sample tablePrescriptions Table



```sql
SELECT DoctorID,COUNT(*) AS TotalPrescriptions
FROM Prescriptions
GROUP BY DoctorID;
```

**Output:**

<img width="1202" height="800" alt="image" src="https://github.com/user-attachments/assets/8ccb93a6-0c77-4aeb-8a69-329c24fae620" />


**Question 3**
---
How many doctors specialize in each medical specialty?

Sample table:Doctors Table



```sql
SELECT Specialty,COUNT(*) AS TotalDocto
FROM Doctors
GROUP BY Specialty;
```

**Output:**

<img width="1222" height="747" alt="image" src="https://github.com/user-attachments/assets/43488047-7dbd-419f-b411-0fcb814e8109" />


**Question 4**
---
Write a SQL query to find how many employees have an income greater than 50K?

Table: employee

name        type
----------  ----------
id          INTEGER
name        TEXT
age         INTEGER
city        TEXT
income      INTEGER

```sql
SELECT COUNT(*) AS employees_count
FROM employee
WHERE income>50000;
```

**Output:**

<img width="1231" height="390" alt="image" src="https://github.com/user-attachments/assets/066422a7-46a3-4d78-96c2-59868b2b8f54" />


**Question 5**
---
Write a SQL query to find the difference between the maximum and minimum price of fruits?

Table: fruits

name        type
----------  ----------
id          INTEGER
name        TEXT
unit        TEXT
inventory   INTEGER
price       REAL
 

```sql
SELECT MAX(price)-MIN(price) AS price_diff
FROM fruits;
```

**Output:**

<img width="1241" height="389" alt="image" src="https://github.com/user-attachments/assets/d3174e72-0411-413f-b7a3-f7b46be574bb" />


**Question 6**
---
Write a SQL query to find  how many employees work in California?

Table: employee

name        type
----------  ----------
id          INTEGER
name        TEXT
age         INTEGER
city        TEXT
income      INTEGER
 

```sql
SELECT COUNT(*) AS employees_in_california
FROM employee
WHERE city='California';
```

**Output:**

<img width="1233" height="391" alt="image" src="https://github.com/user-attachments/assets/35d58adc-b179-4c78-86e4-991aa72e2d62" />


**Question 7**
---
Write a SQL query to calculate total purchase amount of all orders. Return total purchase amount.

Sample table: orders

ord_no      purch_amt   ord_date    customer_id  salesman_id

----------  ----------  ----------  -----------  -----------

70001       150.5       2012-10-05  3005         5002

70009       270.65      2012-09-10  3001         5005

70002       65.26       2012-10-05  3002         5001

```sql
SELECT SUM(purch_amt) AS TOTAL
FROM orders;
```

**Output:**

<img width="1226" height="363" alt="image" src="https://github.com/user-attachments/assets/0ca5a7cf-85b6-4355-b2a5-c30822b3349a" />


**Question 8**
---
Write the SQL query that accomplishes the selection of total number of products for each category from the "products" table, and includes only those products where the minimum category ID is less than 3.

Sample table: products



```sql
SELECT category_id,count(product_name)
FROM products
WHERE category_id<3
GROUP BY category_id;
```

**Output:**

<img width="1236" height="430" alt="image" src="https://github.com/user-attachments/assets/6760f7fa-d867-46d3-a205-b23b4d079e9a" />


**Question 9**
---
Write the SQL query that achieves the grouping of data by age, calculates the minimum income for each age group, and includes only those age groups where the minimum income is less than 1,000,000.

Sample table: employee



```sql
SELECT age,MIN(income) AS Income
FROM employee
GROUP BY age
HAVING MIN(income)<1000000;
```

**Output:**

<img width="1239" height="502" alt="image" src="https://github.com/user-attachments/assets/bcff2fb1-a6fe-47ac-a9d1-31af18905ee2" />


**Question 10**
---
Write the SQL query that accomplishes the grouping of data by age, calculates the maximum income for each age group, and includes only those age groups where the maximum income is greater than 2,000,000.

Sample table: employee



```sql
SELECT age,MAX(income)
FROM employee
GROUP BY age
HAVING MAX(income)>2000000;
```

**Output:**

<img width="1218" height="433" alt="image" src="https://github.com/user-attachments/assets/81876190-ea83-4c06-ae58-cd4f81afc5cb" />



## RESULT
Thus, the SQL queries to implement aggregate functions, GROUP BY, and HAVING clause have been executed successfully.
