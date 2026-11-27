
# DBMS Day 8 - SQL Joins (Part 1: Basic Joins)

**Day:** 8 of 20  
**Duration:** 1.5 hours  
**Goal:** Understand how to combine data from two tables using `INNER JOIN`, `LEFT JOIN`, and `RIGHT JOIN`, and write JOIN queries confidently for technical interviews.

---

## 1. What Is a JOIN?

A **JOIN** combines records from two or more tables using related columns.

### Why JOINs Are Needed

College information is often stored in separate tables:

#### `students`

| student_id | name | dept_id |
|---|---|---:|
| 101 | Aishwarya | 1 |
| 102 | Priya | 2 |
| 103 | Sneha | 1 |
| 104 | Rahul | 3 |
| 105 | Kiran | 4 |

#### `departments`

| dept_id | dept_name |
|---:|---|
| 1 | BCA |
| 2 | BBA |
| 3 | BCom |

The shared column is `dept_id`. It connects each student's department ID to a department record.

---

## 2. Primary Key and Foreign Key

| Term | Definition | Example |
|---|---|---|
| Primary key | Uniquely identifies each record in a table | `departments.dept_id` |
| Foreign key | Refers to a primary key in another table | `students.dept_id` |

### Table Relationship

```text
departments.dept_id (Primary Key)
        |
        +---- 1 : BCA
        +---- 2 : BBA
        +---- 3 : BCom
                    |
                    | MATCHES
                    v
students.dept_id (Foreign Key)
        |
        +---- 101 : Aishwarya : 1
        +---- 102 : Priya     : 2
        +---- 103 : Sneha     : 1
```

**Interview point:** A JOIN works when the tables have a logical relationship through matching columns. A database foreign-key constraint is not required.

---

## 3. INNER JOIN

### Definition

`INNER JOIN` returns only records that have matching values in both tables.

### Syntax

```sql
SELECT columns
FROM table1
INNER JOIN table2
  ON table1.column = table2.column;
```

### Example

```sql
SELECT s.name, d.dept_name
FROM students s
INNER JOIN departments d
  ON s.dept_id = d.dept_id;
```

### Result

| name | dept_name |
|---|---|
| Aishwarya | BCA |
| Priya | BBA |
| Sneha | BCA |
| Rahul | BCom |

Kiran is not displayed because `dept_id = 4` has no matching department record.

**Memory rule:** `INNER JOIN` returns only matching records.

---

## 4. LEFT JOIN

### Definition

`LEFT JOIN` returns all records from the left table and matching records from the right table.

If there is no match in the right table, the right-side columns contain `NULL`.

### Syntax

```sql
SELECT columns
FROM table1
LEFT JOIN table2
  ON table1.column = table2.column;
```

### Example

```sql
SELECT s.name, d.dept_name
FROM students s
LEFT JOIN departments d
  ON s.dept_id = d.dept_id;
```

### Result

| name | dept_name |
|---|---|
| Aishwarya | BCA |
| Priya | BBA |
| Sneha | BCA |
| Rahul | BCom |
| Kiran | NULL |

Kiran is displayed because `students` is the left table, and a LEFT JOIN keeps every left-table record.

**Memory rule:** `LEFT JOIN` keeps all left records and matching right records.

---

## 5. RIGHT JOIN

### Definition

`RIGHT JOIN` returns all records from the right table and matching records from the left table.

If there is no match in the left table, the left-side columns contain `NULL`.

### Syntax

```sql
SELECT columns
FROM table1
RIGHT JOIN table2
  ON table1.column = table2.column;
```

### Example

```sql
SELECT s.name, d.dept_name
FROM students s
RIGHT JOIN departments d
  ON s.dept_id = d.dept_id;
```

### Result

| name | dept_name |
|---|---|
| Aishwarya | BCA |
| Sneha | BCA |
| Priya | BBA |
| Rahul | BCom |

The result includes every department. For example, if department `4 - BSc` is added, the output includes:

| name | dept_name |
|---|---|
| NULL | BSc |

**Memory rule:** `RIGHT JOIN` keeps all right records and matching left records.

---

## 6. Comparison of Basic JOINs

| JOIN | Records Returned |
|---|---|
| `INNER JOIN` | Only matching records from both tables |
| `LEFT JOIN` | All left-table records plus matching right-table records |
| `RIGHT JOIN` | All right-table records plus matching left-table records |

### Easy Memory Trick

- **INNER** -> Common records
- **LEFT** -> Keep everything on the left
- **RIGHT** -> Keep everything on the right

---

## 7. Table Aliases

An **alias** is a temporary short name for a table.

### Without Alias

```sql
SELECT students.name, departments.dept_name
FROM students
INNER JOIN departments
  ON students.dept_id = departments.dept_id;
```

### With Alias

```sql
SELECT s.name, d.dept_name
FROM students s
INNER JOIN departments d
  ON s.dept_id = d.dept_id;
```

- `s` is the alias for `students`
- `d` is the alias for `departments`
- Both queries return the same result

---

## 8. JOIN with WHERE

Use `WHERE` to filter the records returned by a JOIN.

### Example: Display only BCA students

```sql
SELECT s.name, d.dept_name
FROM students s
INNER JOIN departments d
  ON s.dept_id = d.dept_id
WHERE d.dept_name = 'BCA';
```

### Result

| name | dept_name |
|---|---|
| Aishwarya | BCA |
| Sneha | BCA |

---

## 9. JOIN with Multiple Conditions

Additional conditions can be included in the JOIN condition.

```sql
SELECT s.name, d.dept_name
FROM students s
INNER JOIN departments d
  ON s.dept_id = d.dept_id
 AND d.dept_name = 'BCA';
```

For an `INNER JOIN`, this example produces the same result as using `WHERE d.dept_name = 'BCA'`.

---

## 10. Practical Session in MySQL

### Step 1: Create the Tables

```sql
CREATE TABLE students_join (
    student_id INT PRIMARY KEY,
    name VARCHAR(50),
    dept_id INT
);

CREATE TABLE departments_join (
    dept_id INT PRIMARY KEY,
    dept_name VARCHAR(50)
);
```

### Step 2: Insert Records

```sql
INSERT INTO students_join VALUES
(101, 'Aishwarya', 1),
(102, 'Priya', 2),
(103, 'Sneha', 1),
(104, 'Rahul', 3),
(105, 'Kiran', 4);

INSERT INTO departments_join VALUES
(1, 'BCA'),
(2, 'BBA'),
(3, 'BCom');
```

### Step 3: Execute the JOIN Queries

#### INNER JOIN

```sql
SELECT s.name, d.dept_name
FROM students_join s
INNER JOIN departments_join d
  ON s.dept_id = d.dept_id;
```

#### LEFT JOIN

```sql
SELECT s.name, d.dept_name
FROM students_join s
LEFT JOIN departments_join d
  ON s.dept_id = d.dept_id;
```

#### RIGHT JOIN

```sql
SELECT s.name, d.dept_name
FROM students_join s
RIGHT JOIN departments_join d
  ON s.dept_id = d.dept_id;
```

---

## 11. Important Interview Questions

### Q1. What is an SQL JOIN?

An SQL JOIN combines data from two or more tables using related columns.

### Q2. What is the difference between INNER JOIN and LEFT JOIN?

- `INNER JOIN` returns only matching records.
- `LEFT JOIN` returns every left-table record and matching right-table records.

### Q3. What happens when no right-table record matches in a LEFT JOIN?

The right-table columns contain `NULL`.

### Q4. Is JOIN the same as INNER JOIN in MySQL?

Yes. In MySQL, `JOIN` without a type means `INNER JOIN`.

### Q5. Can more than two tables be joined?

Yes. Multiple JOIN statements can be used to join several tables.

### Q6. Can WHERE be used with JOIN?

Yes. `WHERE` filters the records produced by the JOIN.

---

## 12. Test Your Understanding

### 1. Which JOIN returns only matching records?

- A. LEFT JOIN
- B. INNER JOIN
- C. RIGHT JOIN

**Answer:** B

### 2. Which JOIN keeps all records from the left table?

- A. RIGHT JOIN
- B. INNER JOIN
- C. LEFT JOIN

**Answer:** C

### 3. Which JOIN keeps all records from the right table?

- A. RIGHT JOIN
- B. LEFT JOIN
- C. INNER JOIN

**Answer:** A

### 4. What is the purpose of ON in a JOIN?

- A. Sort records
- B. Specify the matching condition
- C. Delete records

**Answer:** B

### 5. What does an unmatched right-side value show in a LEFT JOIN?

- A. 0
- B. NULL
- C. Error

**Answer:** B

**Score:** 5/5

---

## 13. 90-Minute Study Plan

| Time | Activity |
|---|---|
| 15 minutes | JOIN basics, primary key, and foreign key |
| 30 minutes | INNER JOIN, LEFT JOIN, and RIGHT JOIN |
| 15 minutes | Aliases, WHERE, and multiple conditions |
| 20 minutes | Execute all practical queries |
| 10 minutes | Review interview questions and quiz |

---

## 14. Day 8 Completion Checklist

- [ ] Understand why JOINs are used
- [ ] Understand primary-key and foreign-key relationships
- [ ] Write an INNER JOIN independently
- [ ] Write a LEFT JOIN independently
- [ ] Write a RIGHT JOIN independently
- [ ] Understand table aliases
- [ ] Use WHERE with JOIN
- [ ] Complete all practical queries

## 15. Next Topic

**Day 9:**

- FULL OUTER JOIN
- SELF JOIN
- CROSS JOIN
- Multiple-table JOINs
- JOIN with GROUP BY and HAVING
- Advanced interview problems
