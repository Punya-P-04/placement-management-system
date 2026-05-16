# 💼 Placement Management System

A full-stack web application designed to simplify and manage placement-related activities through a centralized platform. The system provides seamless interaction between the frontend and backend using REST APIs, enabling efficient handling of student data and placement operations.

---

# ⚒️ Tech Stack

### Frontend
- React.js
- JavaScript
- HTML5
- CSS3
- Axios

### Backend
- Java
- Spring Boot
- Spring Data JPA
- REST APIs
- Maven

### Database
- PostgreSQL

---

# 📌 Features

- Student profile management
- Placement registration and tracking
- User authentication system
- CRUD operations for student records
- REST API communication
- Responsive frontend interface
- PostgreSQL database integration

---

# 🧩 System Architecture

- React.js for frontend development
- Spring Boot for backend services
- REST APIs for client-server communication
- PostgreSQL for database management
- Maven for dependency management

---

# 🔧 Getting Started

## Prerequisites

- Java JDK
- Maven
- Node.js & npm
- PostgreSQL

---

## Database Setup

Create a PostgreSQL database before running the backend.

```sql
CREATE DATABASE placement_management;
```

Update your database credentials inside:

```bash
src/main/resources/application.properties
```

Example:

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/placement_management
spring.datasource.username=your_username
spring.datasource.password=your_password
```

---

## Clone the Repository

```bash
git clone https://github.com/Punya-P-04/placement-management-system.git
```

---

## Backend Setup

```bash
cd backend
mvn spring-boot:run
```

Backend runs on:

```bash
http://localhost:8080
```

---

## Frontend Setup

```bash
cd frontend
npm install
npm start
```

Frontend runs on:

```bash
http://localhost:3000
```