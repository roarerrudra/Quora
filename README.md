# 📌 Quora Backend API Project

## 📖 Overview

This project is a backend implementation of a Quora-like platform developed using **Spring Boot**, **PostgreSQL**, and **REST APIs**. It allows users to register, authenticate, post questions, answer them, and perform role-based operations.

The application follows a **multi-module architecture** and implements secure authentication using **JWT tokens**.

---

## 🏗️ Project Structure

```
quora/
├── quora-api        → REST Controllers & API layer
├── quora-service    → Business logic layer
├── quora-db         → Database configuration & SQL scripts
```

### 🔹 Modules Description

* **quora-api**

  * Controllers for User, Question, Answer, and Admin
  * Exception handling
  * API request/response models

* **quora-service**

  * Business logic implementation
  * DAO layer for database interaction
  * Entity classes mapped to database tables

* **quora-db**

  * Database configuration
  * SQL schema and test data setup

---

## ⚙️ Technologies Used

* Java
* Spring Boot
* Hibernate / JPA
* PostgreSQL
* Maven
* JWT Authentication
* Swagger (API documentation)

---

## 🚀 Features

### 👤 User Management

* User Signup
* User Signin (JWT Authentication)
* User Signout

### ❓ Question Management

* Create Question
* Edit Question
* Delete Question
* Get All Questions
* Get Questions by User

### 💬 Answer Management

* Create Answer
* Edit Answer
* Delete Answer
* Get Answers for a Question

### 🛡️ Admin Operations

* Delete User (Admin only)

---

## 🔐 Authentication & Authorization

* Authentication is implemented using **JWT tokens**
* Token must be passed in the `Authorization` header
* Role-based access:

  * **Admin** → Full access
  * **Non-admin** → Limited access

---

## 🗄️ Database Setup

### Step 1: Create Database

```sql
CREATE DATABASE quora;
```

---

### Step 2: Configure Properties

Update file:

```
quora-db/src/main/resources/config/localhost.properties
```

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/quora
spring.datasource.username=YOUR_USERNAME
spring.datasource.password=YOUR_PASSWORD
```

---

### Step 3: Setup Tables & Data

```bash
cd quora-db
mvn clean install -Psetup
```

---

## ▶️ Running the Application

```bash
mvn clean install -DskipTests
```

Then run the Spring Boot application.

---

## 🧪 Running Tests

Before running tests, ensure database is populated:

```bash
cd quora-db
mvn clean install -Psetup
```

Then:

```bash
mvn test
```

---

## 📌 API Endpoints (Sample)

| Method | Endpoint                     | Description       |
| ------ | ---------------------------- | ----------------- |
| POST   | /user/signup                 | Register new user |
| POST   | /user/signin                 | Authenticate user |
| POST   | /user/signout                | Logout user       |
| GET    | /question/all                | Get all questions |
| POST   | /question/create             | Create question   |
| POST   | /question/{id}/answer/create | Create answer     |

---

## ⚠️ Important Notes

* UUID is used as the primary identifier
* Passwords are stored in encrypted format
* All APIs require proper authentication tokens (except signup/signin)
* Exact error codes and messages are used as per specification

---

## 🧑‍💻 GitHub Workflow

* Project initialized and managed using GitHub
* Feature branches created for different modules
* Pull requests used for merging changes
* Code reviews performed before merging

---

## 📬 Submission Details

* Project hosted on GitHub
* Repository contains complete source code
* Application runs without modifications

---

## 🎯 Conclusion

This project demonstrates the implementation of a scalable backend system with proper architecture, authentication, and database integration, following best practices in REST API development.

---
