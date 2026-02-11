# Java CRUD Application

A simple yet comprehensive CRUD (Create, Read, Update, Delete) application built with Spring Boot and MySQL.

## Features

- **Create**: Add new users to the database
- **Read**: Retrieve all users or search by ID/Email
- **Update**: Modify existing user information
- **Delete**: Remove single or all users
- **REST API**: Full RESTful endpoints for all operations
- **Cross-Origin**: CORS enabled for frontend integration

## Project Structure

```
src/
├── main/
│   ├── java/
│   │   └── com/example/
│   │       ├── CrudApplication.java          # Main application entry point
│   │       ├── model/
│   │       │   └── User.java                 # User entity model
│   │       ├── repository/
│   │       │   └── UserRepository.java       # Data access layer
│   │       ├── service/
│   │       │   └── UserService.java          # Business logic layer
│   │       └── controller/
│   ��           └── UserController.java       # REST API endpoints
│   └── resources/
│       └── application.properties            # Configuration file
└── pom.xml                                   # Maven dependencies
```

## Prerequisites

- Java 8 or higher
- Maven 3.6+
- MySQL 5.7+
- IDE (IntelliJ IDEA, Eclipse, or VS Code)

## Installation & Setup

### 1. Clone the Repository
```bash
git clone https://github.com/Dubey10/testJava.git
cd testJava
```

### 2. Create Database
```sql
CREATE DATABASE crud_db;
USE crud_db;
```

### 3. Configure Database
Edit `src/main/resources/application.properties`:
```properties
spring.datasource.url=jdbc:mysql://localhost:3306/crud_db
spring.datasource.username=your_username
spring.datasource.password=your_password
```

### 4. Build and Run
```bash
# Build the project
mvn clean install

# Run the application
mvn spring-boot:run
```

The application will start on `http://localhost:8080`

## API Endpoints

### 1. Create User
```
POST /api/users
Content-Type: application/json

{
  "name": "John Doe",
  "email": "john@example.com",
  "phone": "1234567890",
  "address": "123 Main St"
}
```

### 2. Get All Users
```
GET /api/users
```

### 3. Get User by ID
```
GET /api/users/{id}
```

### 4. Get User by Email
```
GET /api/users/email/{email}
```

### 5. Update User
```
PUT /api/users/{id}
Content-Type: application/json

{
  "name": "Jane Doe",
  "email": "jane@example.com",
  "phone": "0987654321",
  "address": "456 Oak Ave"
}
```

### 6. Delete User
```
DELETE /api/users/{id}
```

### 7. Delete All Users
```
DELETE /api/users
```

## User Model

```java
{
  "id": 1,
  "name": "John Doe",
  "email": "john@example.com",
  "phone": "1234567890",
  "address": "123 Main St"
}
```

## Dependencies

- Spring Boot Starter Web
- Spring Boot Starter Data JPA
- Hibernate Core
- MySQL Connector Java
- Lombok (for reducing boilerplate)

## Testing with cURL

### Create a User
```bash
curl -X POST http://localhost:8080/api/users \
  -H "Content-Type: application/json" \
  -d '{"name":"John","email":"john@test.com","phone":"1234567890","address":"123 Main St"}'
```

### Get All Users
```bash
curl http://localhost:8080/api/users
```

### Get User by ID
```bash
curl http://localhost:8080/api/users/1
```

### Update User
```bash
curl -X PUT http://localhost:8080/api/users/1 \
  -H "Content-Type: application/json" \
  -d '{"name":"Jane","email":"jane@test.com","phone":"9876543210","address":"456 Oak Ave"}'
```

### Delete User
```bash
curl -X DELETE http://localhost:8080/api/users/1
```

## Database Schema

The application automatically creates the `users` table with the following structure:

```sql
CREATE TABLE users (
  id BIGINT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(255) NOT NULL,
  email VARCHAR(255) NOT NULL UNIQUE,
  phone VARCHAR(20) NOT NULL,
  address VARCHAR(255) NOT NULL
);
```

## Configuration Details

- **Server Port**: 8080
- **Context Path**: / (root)
- **Hibernate DDL Auto**: update (automatically creates/updates tables)
- **Database Dialect**: MySQL8Dialect

## Future Enhancements

- Add authentication and authorization
- Implement pagination and sorting
- Add input validation
- Create unit tests
- Add error handling
- Implement logging
- Add Swagger/OpenAPI documentation

## Author

Dubey10

## License

This project is open source and available under the MIT License.