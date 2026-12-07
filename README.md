# SVNIT University Portal

A console-based **University Course & Academic Management System** built in **Java** with **JDBC** and **MySQL**. The portal provides role-based workflows for **Students**, **Professors**, and **Administrators**, covering user onboarding and verification, course management, credit-capped course registration, grading, SGPA/CGPA tracking, and complaint resolution.

---

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Architecture Overview](#architecture-overview)
- [Database Schema](#database-schema)
- [Prerequisites](#prerequisites)
- [Getting Started](#getting-started)
- [Usage Guide](#usage-guide)
- [Business Rules & Validations](#business-rules--validations)
- [Configuration Notes](#configuration-notes)

---

## Features

### Student
- **Sign Up & Login**: Self-registration (pending admin approval) and credential-based login.
- **Course Discovery**: View courses offered for the student's current semester.
- **Course Registration**: Enroll in available semester courses with automated checks for duplicate enrollment, seat limits, 20-credit semester cap, and course prerequisites.
- **Schedule Viewer**: View enrolled courses along with timings, classroom locations, and assigned professor names.
- **Academic Progress**: Calculate semester **SGPA** and overall **CGPA** (credit-weighted), detect failed courses, and persist updated CGPA to the database.
- **Drop Courses**: Drop currently registered courses.
- **Complaint Management**: Submit new complaints and track resolution status.

### Professor
- **Sign Up & Login**: Self-registration with skills and office hours (pending admin approval) and credential-based login.
- **Course Management**: View assigned courses and update course attributes (`syllabus`, `timings`, `credits`, `prerequisites`, `course_limit`, or professor `office_hours`).
- **Roster View**: View details (ID, name, email, semester, CGPA) of students enrolled in a specific course.

### Administrator
- **Admin Authentication**: Dedicated administrator login.
- **Course Administration**: View all courses, add new courses in batch, and delete courses by course code.
- **Student Record Management**: Look up student profiles, update student fields (`name`, `semester`, `phone_number`, `address`), and assign course grades.
- **Professor Assignment**: View verified professors and assign them to courses.
- **Account Verification**: Review pending student and professor sign-ups, approve accounts, and provision login credentials in the `Users` table.
- **Complaint Resolution**: View all submitted student complaints and record resolutions (marking them `Resolved`).

---

## Tech Stack

- **Language**: Java (JDK 8+)
- **Database**: MySQL
- **Connectivity**: JDBC (`java.sql.*` + MySQL Connector/J)
- **Interface**: Interactive CLI (`java.util.Scanner`)

---

## Project Structure

```text
University/
├── Main.java            # Application entry point and role selection menu
├── Users.java           # Abstract base class for all portal user roles
├── Student.java         # Student workflows (registration, schedule, GPA, complaints)
├── Professor.java       # Professor workflows (course updates, enrolled students)
├── Administrator.java   # Admin workflows (CRUD, verification, grading, complaints)
└── DatabaseHelper.java  # MySQL JDBC connection and parameterized query helpers
```

---

## Architecture Overview

```text
                        ┌─────────────────────────┐
                        │          Main           │
                        │    (Role & Auth CLI)    │
                        └────────────┬────────────┘
                                     │
                                     ▼
                        ┌─────────────────────────┐
                        │     abstract Users      │
                        │  - email, password      │
                        │  + isValidUser()        │
                        │  + functionality()      │
                        │  + logOut()             │
                        └────────────┬────────────┘
         ┌───────────────────────────┼───────────────────────────┐
         ▼                           ▼                           ▼
┌──────────────────────┐  ┌──────────────────────┐  ┌─────────────────────────┐
│       Student        │  │      Professor       │  │      Administrator      │
├──────────────────────┤  ├──────────────────────┤  ├─────────────────────────┤
│ • Sign up / Log in   │  │ • Sign up / Log in   │  │ • Hardcoded Admin login │
│ • Browse courses     │  │ • View own courses   │  │ • Add / delete courses  │
│ • Register / Drop    │  │ • Update course info │  │ • Assign professors     │
│ • View schedule      │  │   & office hours     │  │ • Verify new accounts   │
│ • Track SGPA / CGPA  │  │ • View enrolled      │  │ • Update records/grades │
│ • File & track       │  │   students           │  │ • View & resolve        │
│   complaints         │  │                      │  │   complaints            │
└──────────┬───────────┘  └──────────┬───────────┘  └────────────┬────────────┘
           │                         │                           │
           └─────────────────────────┼───────────────────────────┘
                                     ▼
                        ┌─────────────────────────┐
                        │     DatabaseHelper      │
                        │    (MySQL via JDBC)     │
                        └─────────────────────────┘
```

### How Each Role Works
- **`Student`** (`Student.java`): Authenticates via `Users` (after admin approval), reads semester offerings from `Courses`, writes enrollments to `Enrollments` (enforcing prerequisites, seat limits, and the 20-credit cap), computes SGPA/CGPA (saving CGPA back to `Students`), and submits/tracks entries in `Complaints`.
- **`Professor`** (`Professor.java`): Authenticates via `Users` (after admin approval), reads and updates assigned `Courses` (or `Professors.office_hours`), and queries `Students` joined via `Enrollments` to inspect course rosters.
- **`Administrator`** (`Administrator.java`): Authenticates with built-in admin credentials, manages `Courses`, assigns verified `Professors` to courses, grades `Enrollments` and updates `Students` records, approves pending `Students`/`Professors` (creating login rows in `Users`), and resolves `Complaints`.

---

## Database Schema

The application connects to MySQL at `jdbc:mysql://localhost:3306/sys`. Run the following SQL script in your MySQL instance before starting the application to create the required tables:

```sql
CREATE DATABASE IF NOT EXISTS sys;
USE sys;

CREATE TABLE IF NOT EXISTS Users (
    email VARCHAR(255) PRIMARY KEY,
    password VARCHAR(255) NOT NULL
);

CREATE TABLE IF NOT EXISTS Students (
    student_id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    email VARCHAR(255) NOT NULL UNIQUE,
    semester INT NOT NULL,
    phone_number VARCHAR(20),
    address TEXT,
    password VARCHAR(255) NOT NULL,
    cgpa DECIMAL(4, 2) DEFAULT 0.00,
    status VARCHAR(10) DEFAULT 'No'
);

CREATE TABLE IF NOT EXISTS Professors (
    professor_id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    email VARCHAR(255) NOT NULL UNIQUE,
    phone_number VARCHAR(20),
    address TEXT,
    password VARCHAR(255) NOT NULL,
    skills TEXT,
    office_hours VARCHAR(255),
    verified VARCHAR(10) DEFAULT 'No'
);

CREATE TABLE IF NOT EXISTS Courses (
    course_id INT AUTO_INCREMENT PRIMARY KEY,
    course_code VARCHAR(50) NOT NULL UNIQUE,
    title VARCHAR(255) NOT NULL,
    professor_id INT NULL,
    credits INT NOT NULL,
    prerequisites VARCHAR(50) NULL,
    timings VARCHAR(100),
    semester INT NOT NULL,
    location VARCHAR(100),
    syllabus TEXT,
    course_limit INT NOT NULL,
    no_of_registration INT DEFAULT 0,
    FOREIGN KEY (professor_id) REFERENCES Professors(professor_id) ON DELETE SET NULL
);

CREATE TABLE IF NOT EXISTS Enrollments (
    enrollment_id INT AUTO_INCREMENT PRIMARY KEY,
    student_id INT NOT NULL,
    course_code VARCHAR(50) NOT NULL,
    status VARCHAR(20) NOT NULL,
    semester INT NOT NULL,
    point INT DEFAULT 0,
    FOREIGN KEY (student_id) REFERENCES Students(student_id) ON DELETE CASCADE,
    FOREIGN KEY (course_code) REFERENCES Courses(course_code) ON DELETE CASCADE
);

CREATE TABLE IF NOT EXISTS Complaints (
    complaint_id INT AUTO_INCREMENT PRIMARY KEY,
    student_id INT NOT NULL,
    description TEXT NOT NULL,
    status VARCHAR(20) DEFAULT 'Pending',
    resolution TEXT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (student_id) REFERENCES Students(student_id) ON DELETE CASCADE
);
```

---

## Prerequisites

1. **Java Development Kit (JDK)** — JDK 8 or higher installed and available on your `PATH`.
2. **MySQL Server** — Running locally on port `3306`.
3. **MySQL Connector/J** — Download the JDBC driver `.jar` (e.g., `mysql-connector-j-8.x.x.jar`) from the [MySQL Connector/J downloads page](https://dev.mysql.com/downloads/connector/j/).

---

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/eslavthsandeep/University.git
cd University
```

### 2. Initialize the Database

Execute the SQL script in the [Database Schema](#database-schema) section against your MySQL server:

```bash
mysql -u root -p < schema.sql
```

### 3. Configure Database Connection

Open `DatabaseHelper.java` and update the JDBC URL, username, and password to match your local MySQL configuration:

```java
connection = DriverManager.getConnection("jdbc:mysql://localhost:3306/sys", "root", "YOUR_MYSQL_PASSWORD");
```

### 4. Compile the Project

Place the MySQL Connector/J `.jar` file in an accessible path (e.g., `lib/mysql-connector-j.jar`) and compile all Java source files:

```bash
javac *.java
```

### 5. Run the Application

Include both the current directory and the MySQL Connector/J JAR in the classpath:

- **Windows (PowerShell / CMD)**:
  ```powershell
  java -cp ".;path\to\mysql-connector-j.jar" Main
  ```

- **Linux / macOS**:
  ```bash
  java -cp ".:path/to/mysql-connector-j.jar" Main
  ```

---

## Usage Guide

When the application launches, you will see the main portal menu:

```text
<------WELCOME TO SVNIT PORTAL------>
Enter your role :
1-Student
2-Professor
3-Administrator
4-Exit
----------------------------------
```

### Typical End-to-End Flow

1. **Register a Student & Professor**:
   - Choose `1` (Student) or `2` (Professor), enter an email and password, and select `2- Sign Up` to submit profile details.
   - New accounts remain unverified (`status = 'No'` / `verified = 'No'`) until approved.
2. **Log In as Administrator**:
   - Choose `3` (Administrator) and enter the default credentials defined in `Administrator.java`:
     - **Email**: `admin123@gmail.com`
     - **Password**: `Admin@1234`
   - Use options `5-Verify Students` and `6-Verify Professor` to approve pending accounts (this creates login entries in `Users`).
   - Use `1-Manage Course` to add courses and `3-Assign Professor to Courses` to link verified professors.
3. **Log In as Professor**:
   - Choose `2` (Professor) and select `1- Log in` to view/update assigned courses or inspect enrolled students.
4. **Log In as Student**:
   - Choose `1` (Student) and select `1- Log in` to browse courses, register (up to 20 credits), view schedule, drop courses, track SGPA/CGPA, or file complaints.
5. **Grade & Resolve**:
   - The Administrator can enter grade points via `2-Manage Student Records` -> `2-Update Students records` -> `grades`, and resolve complaints via `4-Handle Complaints`.

---

## Business Rules & Validations

- **Account Verification Gate**: Students and professors cannot log in until an administrator verifies them, which copies their credentials into the `Users` table.
- **Semester Credit Limit**: A student cannot register for more than **20 total credits** in a single semester.
- **Course Capacity**: Registration is blocked once `no_of_registration >= course_limit`.
- **Prerequisites**: If a course has a non-null `prerequisites` value, the student must already have a record for that prerequisite course code in `Enrollments`.
- **Pass/Fail Threshold**: When the administrator enters grade points:
  - `points < 5` sets enrollment status to `Failed`.
  - `points >= 5` sets enrollment status to `Completed`.
- **Semester Promotion Lock**: An administrator cannot update a student's `semester` if the student has any course with `status = 'Failed'`.
- **GPA Calculation**:
  - **SGPA** = `SUM(point * credits) / SUM(credits)` for `Completed` courses in the student's current semester.
  - **CGPA** = `SUM(point * credits) / SUM(credits)` across all `Completed` courses (only computed when there are no `Failed` courses in the current semester).

---

## Configuration Notes

- **Hardcoded Credentials**: `DatabaseHelper.java` contains default local MySQL credentials, and `Administrator.java` contains hardcoded admin credentials (`admin123@gmail.com` / `Admin@1234`). Update these before deploying or sharing in non-local environments.
- **Column Naming in Admin Student Updates**: When updating a student's phone number via the Administrator menu (`updateStudentsRecords`), enter `phone_number` as the field name so it matches the `Students.phone_number` column in SQL.
- **Professor Course Updates**: When updating professor office hours via `Professor.updateCourse()`, enter `office_hours` as the field name.
