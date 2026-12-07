# 🎓 UNIVERSITY COURSE MANAGEMENT SYSTEM
### A MySQL 8.0 Database Project

> **Organize. Enroll. Analyze.**
>
> A relational database project designed to manage university departments,
> students, courses, instructors, and student enrollments.

---

## ✨ Project at a Glance

| Item | Details |
|---|---|
| Project | University Course Management System |
| Database | `UniversityDB` |
| Database language | MySQL |
| Minimum version | MySQL 8.0+ |
| Tables | 5 |
| Sample records | 54 |

## 🗂️ Database Structure

```text
UniversityDB
│
├── Departments
│   ├── DepartmentID (PK)
│   └── DepartmentName
│
├── Students
│   ├── StudentID (PK)
│   ├── FirstName
│   ├── LastName
│   ├── Email
│   ├── BirthDate
│   └── EnrollmentDate
│
├── Courses
│   ├── CourseID (PK)
│   ├── CourseName
│   ├── DepartmentID (FK)
│   └── Credits
│
├── Instructors
│   ├── InstructorID (PK)
│   ├── FirstName
│   ├── LastName
│   ├── Email
│   ├── DepartmentID (FK)
│   └── Salary
│
└── Enrollments
    ├── EnrollmentID (PK)
    ├── StudentID (FK)
    ├── CourseID (FK)
    └── EnrollmentDate
```

**Relationship overview**
- One department can have many courses.
- One department can have many instructors.
- Students and courses are connected through the Enrollments table.
- A student can enroll in multiple courses, and a course can have multiple students.
- A student cannot be enrolled in the same course twice because of a unique constraint.

## 📦 Project Files

| File | Purpose |
|---|---|
| `UniversityDB.sql` | Creates the database, tables, and sample data |
| `Output_Queries.sql` | Runs SELECT queries to display and analyze records |
| `Expected_Output.txt` | Shows expected record counts and sample results |
| `README.md` | Main project guide |
| `REALME.md` | This visual-style project overview |

## 🚀 Run the Project

1. Install and open **MySQL Workbench**.
2. Connect to your MySQL server.
3. Open `UniversityDB.sql`.
4. Execute the complete script using the lightning-bolt button.
5. Open `Output_Queries.sql`.
6. Execute it to view students, courses, enrollments, and summary results.

> ⚠️ **Important:** `UniversityDB.sql` starts with `DROP DATABASE IF EXISTS UniversityDB`.
> Running it again deletes and recreates the existing `UniversityDB` database.
> Back up any data you need before running the script.

## 📊 Sample Data Summary

| Table | Records |
|---|---:|
| Departments | 5 |
| Students | 12 |
| Courses | 10 |
| Instructors | 7 |
| Enrollments | 20 |
| **Total** | **54** |

## 🔍 Example Analysis Included

The companion query file demonstrates how to:
- Display all students.
- Join courses with their departments.
- List students with their enrolled courses.
- Count enrollments for each course, including courses with no enrollments.
- Find the instructor or instructors receiving the highest salary.
- Calculate the average number of credits per course.

## 🧠 SQL Concepts Demonstrated

- Database and table creation
- Primary keys and foreign keys
- `AUTO_INCREMENT`, `NOT NULL`, and `UNIQUE` constraints
- `INSERT` statements
- `SELECT` statements
- `INNER JOIN` and `LEFT JOIN`
- Subqueries
- Aggregate functions such as `COUNT()`, `MAX()`, and `AVG()`
- Sorting and grouping

The supplied SQL script also establishes the relational structure needed for
further CRUD operations and more advanced SQL practice.

## 🏁 Project Goal

The goal is to build a clear, practical university database that connects
academic departments, courses, instructors, students, and enrollments in one
organized system.

---

**Made with MySQL 8.0+ | University Database Project**
