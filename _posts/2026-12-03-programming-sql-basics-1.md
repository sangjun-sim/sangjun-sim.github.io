---
title: SQL Basics
date: 2026-12-03 00:13:00 +0900
categories:
  - Programming
  - Others
tags:
  - Database
math: true
toc: true
---

## SQL Basics

What is SQL? SQL is a language to manage and query relational database. For people, a table is an easy way to understand many data. For example, no one will record student ID, subject, and score in a single text. Here, SQL was desgined to help human manage databases. In a database, data is organized into tables. In SQL, a table consists of rows and columns. Row consists of a table, and column determines the type of data. The following table, `students`, shows students' GPAs:

| id  | name        | dept    | year | gpa  |
| --- | ----------- | ------- | ---- | ---- |
| 1   | Minjun Kim  | Physics | 3    | 3.8  |
| 2   | Suji Lee    | CS      | 2    | 3.5  |
| 3   | Jiho Park   | Physics | 4    | 2.9  |
| 4   | Yuna Choi   | Math    | 1    | 3.9  |
| 5   | Doyun Jeong | CS      | 3    | NULL |
| 6   | Jimin Han   | Math    | 2    | 3.1  |

## Basic commands for SQL

If we want to select `id`, `name`, `dept`, and `gpa` for students with GPA of at least 3.5, we write the following query:

``` sqlite
SELECT id, name, dept, gpa
FROM students
WHERE gpa >= 3.5
```

`WHERE` can carry `<>` (not equal), `<` (less than), `>` (greater than), `=` (equal to), and `IS NULL` or `IS NOT NULL`. Then the output will be:

| id  | name       | dept    | gpa |
| --- | ---------- | ------- | --- |
| 1   | Minjun Kim | Physics | 3.8 |
| 2   | Suji Lee   | CS      | 3.5 |
| 4   | Yuna Choi  | Math    | 3.9 |

We can also combine multiple conditions, e.g. GPA larger than 3.5 and smaller than 3.8: `WHERE gpa >= 3.5 AND gpa < 3.8`. The only output will be Suji's data. What about `NULL`? Here, `NULL` means the data is unknown. How can we compare `TRUE(FALSE) AND(OR) NULL`? Since `NULL` is an unknown value, we put `TRUE` or `FALSE` in the statement. For example, if we want to compare `TRUE AND NULL`, we assume `NULL` is `FALSE` or `TRUE`. The result should be either `FALSE` or `TRUE` and it means that we cannot evaluate its logical value! Thus, the results will be `NULL`.

We can sort this table using `ORDER BY`, `DESC` (descending), and `ASC` (ascending):

``` SQLite
SELECT id, name, dept, gpa
FROM students
WHERE gpa >= 3.5
ORDER BY gpa DESC;
```

| id  | name       | dept    | gpa |
| --- | ---------- | ------- | --- |
| 4   | Yuna Choi  | Math    | 3.9 |
| 1   | Minjun Kim | Physics | 3.8 |
| 2   | Suji Lee   | CS      | 3.5 |

If we want to see only single row data, we use `LIMIT`. By setting `LIMIT 1;`, we only see a value at first row from the ordered data. Not only that, `GROUP BY` groups rows by department, and `HAVING` filters the resulting groups:

``` SQLite
SELECT dept, AVG(gpa) AS agg
FROM students
GROUP BY dept
HAVING AVG(gpa) < 3.4;
```

Here, note that we do not reuse `agg` stated in `SELECT`. This is because SQL evaluates in a different order. In SQL, a computer does not interpret as the code is written in order. Even if we write `SELECT` at the first line, the computer executes `FROM` first. The execution order of SQL is 

For this query, the logical execution order is `FROM`, `WHERE` (if present), `GROUP BY`, `HAVING`, `SELECT`, `ORDER BY` (if present), and `LIMIT` (if present): `F-W-G-H-S-O-L` (Fast Workers Go Home, Slow Ones Left.). Therefore, we write `AVG(gpa)` explicitly.

As of `GROUP BY`:

| id  | name        | dept    | year | gpa  |
| --- | ----------- | ------- | ---- | ---- |
| 1   | Minjun Kim  | Physics | 3    | 3.8  |
| 3   | Jiho Park   | Physics | 4    | 2.9  |
| 2   | Suji Lee    | CS      | 2    | 3.5  |
| 5   | Doyun Jeong | CS      | 3    | NULL |
| 4   | Yuna Choi   | Math    | 1    | 3.9  |
| 6   | Jimin Han   | Math    | 2    | 3.1  |

The output of `HAVING` will be `dept: Physics, agg: 3.35`.