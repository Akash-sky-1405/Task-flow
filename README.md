# TaskFlow - Task Management API

## 📌 Overview

**TaskFlow** is a secure, Spring Boot-based backend application designed for efficient task management and user authentication. It provides a robust REST API for users to create, update, delete, and manage tasks, backed by comprehensive role-based authorization. This project demonstrates industry-standard backend architecture using modern Java frameworks.

## 🚀 Features

- **Secure Authentication:** JWT/Session-based user authentication and authorization using Spring Security.
- **Role-Based Access Control:** Granular permissions for different user types.
- **Task Management:** Full CRUD (Create, Read, Update, Delete) operations for tasks.
- **Relational Data Mapping:** Efficient database interactions using Spring Data JPA (Hibernate).
- **RESTful Architecture:** Clean, stateless API endpoints.

## 🛠️ Tech Stack

- **Backend:** Java 17, Spring Boot 3, Spring Security, Spring Data JPA
- **Database:** PostgreSQL
- **Build Tool:** Maven
- **Version Control:** Git

## 📂 Project Structure

The project follows a standard Spring Boot MVC-style architecture:
- `Controller`: Handles incoming HTTP requests and routes.
- `Service`: Contains the core business logic.
- `Repository`: Manages database operations and queries via JPA.
- `Model/Entity`: Represents database tables and schema.
- `Security`: Houses authentication mechanisms and JWT configuration.

## ⚙️ Setup Instructions

### Prerequisites
- Java 17 or higher
- Maven 3.8+
- PostgreSQL
- Git

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/yourusername/TaskFlow.git
   cd TaskFlow
   ```

2. **Configure the Database:**
   Update the `src/main/resources/application.properties` file with your PostgreSQL credentials:
   ```properties
   spring.datasource.url=jdbc:postgresql://localhost:5432/taskflow
   spring.datasource.username=your_postgres_username
   spring.datasource.password=your_postgres_password
   ```

3. **Run the Application:**
   Using Maven, start the Spring Boot server:
   ```bash
   ./mvnw spring-boot:run
   ```

4. **Access the API:**
   The server will start on port 8080. Base URL: `http://localhost:8080`

## 📡 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/getAllTask` | Retrieve all tasks |
| GET | `/gatTask/{id}` | Retrieve a specific task by ID |
| POST | `/addUser` | Register a new user |
| POST | `/addTask` | Create a new task |
| POST | `/updateTask/{id}` | Update an existing task |
| DELETE | `/DeleteTask/{id}` | Delete a task by ID |

## 🔮 Future Enhancements
- Implementation of Swagger/OpenAPI for automated API documentation.
- Addition of unit and integration tests using JUnit and Mockito.
- Deployment configuration using Docker and AWS/Heroku.

## 📄 License
This project is licensed under the Apache 2.0 License.
