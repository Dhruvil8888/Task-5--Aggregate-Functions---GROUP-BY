# Task 5: Aggregate Functions & GROUP BY

## 📌 Task Overview
This task focuses on analyzing datasets using SQL aggregate functions. It demonstrates how to summarize large amounts of data using statistical operations such as counting, averaging, grouping, and filtering grouped results.

---

## 🛠 Tools Used
- **Primary:** MySQL Workbench  
- **Alternatives:** PostgreSQL, BigQuery Sandbox  

---

## 📂 Project Files
- `task5_aggregation_groupby.sql` → SQL aggregation queries  
- `README.md` → Task documentation (this file)

---

## 🎯 Objectives
- Use aggregate functions like COUNT, SUM, AVG, MIN, MAX
- Group records using `GROUP BY`
- Filter grouped data using `HAVING`
- Understand difference between `WHERE` and `HAVING`
- Handle NULL values in aggregates
- Analyze result sets for insights

---

## 🗄 Database & Table Details
- **Database Name:** `intern_training_db`
- **Table Name:** `students`

### Key Columns:
| Column Name | Description |
|------------|------------|
| student_id | Unique student ID |
| full_name | Student name |
| age | Student age |
| email | Student email |

---

## 🧪 SQL Queries Used

### 1. Count total students
```sql

SELECT COUNT(*) AS total_students
FROM students;
2. Find minimum and maximum age
SELECT 
    MIN(age) AS youngest_student,
    MAX(age) AS oldest_student
FROM students;

3. Calculate average age
SELECT AVG(age) AS average_age
FROM students;

4. Group students by age
SELECT age, COUNT(*) AS student_count
FROM students
GROUP BY age;

5. Filter grouped data using HAVING
SELECT age, COUNT(*) AS total
FROM students
GROUP BY age
HAVING COUNT(*) > 1;

6. WHERE vs HAVING
-- WHERE filters rows
SELECT age, COUNT(*) 
FROM students
WHERE age > 20
GROUP BY age;

-- HAVING filters groups
SELECT age, COUNT(*) 
FROM students
GROUP BY age
HAVING age > 20;

7. Handle NULL values
SELECT COUNT(age) AS non_null_ages
FROM students;
