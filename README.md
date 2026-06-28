Student API – Spring Boot + MongoDB
Project Overview

The Student API is a RESTful web service built using Spring Boot and MongoDB.
It allows users to perform basic CRUD operations (Create, Read, Update, Delete) on student data using HTTP requests.

This project demonstrates backend development concepts, API design, and database integration.
-----------------------------------------------------------------------------------------------------------------------------
🛠️ Tech Stack
Java 25
Spring Boot
Spring Web
Spring Data MongoDB
MongoDB
Maven
Postman (for API testing)
-----------------------------------------------------------------------------------------------------------------------------
📂 Project Structure
StudentAPI/
│── src/
│   ├── main/
│   │   ├── java/com/example/studentapi/
│   │   │   ├── controller/
│   │   │   ├── model/
│   │   │   ├── repository/
│   │   │   └── StudentApiApplication.java
│   │   └── resources/
│   │       └── application.properties
│── pom.xml
│── mvnw
│── README.md

-----------------------------------------------------------------------------------------------------------------------------
   Setup Instructions
1. Clone Repository
git clone https://github.com/Iojha-23/StudentAPI.git
2. Open Project

Open in:

IntelliJ IDEA / Eclipse / VS Code
3. Configure MongoDB

Make sure MongoDB is running locally:

mongodb://localhost:27017
4. Run Application
mvn spring-boot:run

Server runs on:

http://localhost:8080
   API Endpoints
    Create Student
POST /students

Request Body:

{
  "name": "Ishan",
  "age": 20,
  "email": "ishan@gmail.com"
}
Get All Students
GET /students
Get Student by ID
GET /students/{id}
Update Student
PUT /students/{id}
Delete Student
DELETE /students/{id}
API Testing

You can test all endpoints using:

Postman
Curl
Browser (GET requests only)
------------------------------------------------------------------------------
  Common Issues!!!!!
Ensure MongoDB is running before starting application
Use correct JSON format in Postman
Do not send null values for integer fields
🎯 Learning Outcomes

This project helped in understanding:

REST API development
Spring Boot architecture
MongoDB integration
CRUD operations
API testing using Postman
Git & GitHub workflow
------------------------------------------------
Group Members
Ishan Ojha    GitHub: Iojha-23
Rishab Patel
Subheksha Pathak
Shital Humagain
------------------------------------------------
Repository Link
https://github.com/Iojha-23/StudentAPI
