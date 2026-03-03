done by Abdrassulayev Yerzat SIS2313 
ID 37662

FOR START!!!
crud>src>main>java>com>yerzat>crud> (RUN) CrudApplication.java

http://localhost:8080/ (FOR ALL)
http://localhost:8080/students (FOR POSTMAN API's)!!!



Student>POST

http://localhost:8080/students
Body:
{
  "firstName": "Yerzat",
  "lastName": "Abdrassulayev",
  "email": "yerzat@gmail.com"
}

GET
http://localhost:8080/students/1

DELETE
http://localhost:8080/students/1

# University Management System

CRUD REST API for managing students, courses, profiles and lessons.

## Features

✔ Student CRUD  
✔ Student ↔ Profile (One-to-One)  
✔ Student ↔ Course (Many-to-Many)  
✔ Course → Lesson (One-to-Many)  
✔ REST API  
✔ Validation  
✔ H2 Database

## API

### Students
POST /students  
GET /students/{id}  
DELETE /students/{id}  
POST /students/{studentId}/courses/{courseId}

### Courses
POST /courses  
GET /courses/{id}  
POST /courses/{courseId}/lessons

## Tech

- Spring Boot  
- Spring Data JPA  
- H2 Database  
- REST API
