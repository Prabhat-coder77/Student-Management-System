# Student Management System

Spring Boot REST API implementation for student admission management, courses, enrollment and student profile management.

The project is a part of Backend Software Developer Assignment and is a demonstration of the development of REST API using Spring Boot, Spring Security, JPA/Hibernate, and MySQL.

---

## Features

### Admin Operations

#### Student Management
- Create student records
- Store student information:
  - Name
  - Date of Birth
  - Gender
  - Unique Student Code
- Add multiple addresses:
  - Permanent Address
  - Correspondence Address
  - Current Address

#### Course Management
- Make and maintain courses
- Course details:
  - Course Name
  - Description
  - Course Type
  - Duration
  - Topics

#### Course Assignment
Use course assignments to add classes to students' calendars.
Many-to-many relationship between Students and Courses

#### Search Functionalities
- By name search students
Assign the student to a course.Assign individual student to a course.

---

### Student Operations

#### Profile Management
Students can update:
- Email
- Mobile Number
- Parent Names
- Address Information

#### Course Enrollment
Students can:
- View assigned courses
- Search assigned topics/courses
- Leave a course

---

## Technology Stack

| Technology | Version |
|------------|----------|
| Java | 17 |
| Spring Boot | 4.x |
| Spring Security | Latest |
Spring Data JPA | Latest |
| Hibernate | Latest |
| MySQL | 8.x |
| Maven | Latest |
| Swagger/OpenAPI | Optional |
| JUnit 

---

## Project Structure

```text
src
 └── main
      ├── java
      │    └── com.sms.studentmanagement
      │          ├── controller
      │          ├── service
      │          ├── repository
      │          ├── entity
      │          ├── dto
      │          ├── security
      │          ├── exception
      │          └── config
      │
      └── resources
           ├── application.properties
           └── data.sql
```

---

## Database Relationships

### Student ↔ Address

Each One Student may use as many Addresses as desired.
- One-to-Many Relationship

```text
Student (1) -------- (N) Address
```

### Student ↔ Course

- One Student can enroll in multiple Courses
One Course can have several students.
- Many-to-Many Relationship

```text
Student (N) -------- (N) Course
```

---

## Authentication

### Admin Login

Only admin users log in with a username and password.

Example:

```http
POST /api/auth/admin/login
```

Request:

```json
{
  "username": "admin",
  "password": "admin123"
}
```

---

### Student Validation

Students authenticate using:

- studentCode
- dateOfBirth

Example:

```http
POST /api/auth/student/validate
```

Request:

```json
{
  "studentCode": "STU001",
  "dateOfBirth": "2001-05-20"
}
```

---

## API Endpoints

### Authentication

| Method | Endpoint |
|----------|----------|
| POST | /api/auth/admin/login |
| POST | /api/auth/student/validate |

---

### Student APIs

| Method | Endpoint | Description |
|----------|----------|----------|
Create a student.POST /api/v1/students - Create Student
Retrieves all students.GET /api/v1/students – Get All Students
GET /api/students/{id} | Get Student By Id |
PUT /api/students/{id} - Update Student
Deletes a student from the system.DELETE /api/students/{id} / Delete Student / Delete a student from the system.
This is a search by student name API call.Search Student By Name | /api/students/search

---

### Course APIs

| Method | Endpoint | Description |
|----------|----------|----------|
Add a new Course.POST /api/courses – Create Course
This will fetch all courses.GET /api/courses - Get All Courses
GET /api/courses/{id} | Get Course By Id |
PUT /api/courses/{id} | Update Course
Deletes a course.DELETE /api/courses/{id} – Delete Course

---

### Enrollment APIs

| Method | Endpoint | Description |
|----------|----------|----------|
Assign Course: POST /api/enrollments/assign
Drops a student from a course.Leave Course | /api/enrollments/remove | DELETE
GET /api/enrollments/student/{id} | Get Student Courses |
GET /api/enrollments/course/{id} returns the students for a given course.

---

## Setup Instructions

### Clone Repository

```bash
git clone https:https://github.com/Prabhat-coder77/Student-Management-System
```

```bash
cd student-management-system
```

---

### Configure Database

Create database:

```sql
CREATE DATABASE smsdb;
```

Update `application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/smsdb
spring.datasource.username=root
spring.datasource.password=test

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

---

### Build Project

```bash
mvn clean install
```

---

### Run Application

```bash
mvn spring-boot:run
```

Application starts on:

```text
http://localhost:8082
```

---

## Swagger Documentation

If Swagger is being used:

```text
http://localhost:8082/swagger-ui.html
```

or

```text
http://localhost:8082/swagger-ui/index.html
```

---

## Testing

Run tests using:

```bash
mvn test
```

---

## Sample Admin Credentials

```text
Username: admin
Password: admin123
```

---

## Future Enhancements

- Pagination & Sorting
- Audit Logging
- Docker Support
- CI/CD Pipeline
- Redis Caching
- Kafka Event Publishing
- AWS Deployment

---

## Author

Prabhat Gouda

Backend Software Developer Assignment

It has been developed with Spring Boot, JPA/Hibernate, REST APIs and Spring Security.
