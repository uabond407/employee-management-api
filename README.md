# Employee Management REST API

A straightforward REST API for managing employee records, built with Spring Boot and MySQL. This project covers the typical patterns you'd use in a production Spring Boot application — validation, pagination, exception handling, and a clean layered architecture.

---

## Tech Stack

- **Java 17**
- **Spring Boot 3.2**
- **Spring Data JPA**
- **MySQL**
- **Maven**
- **Lombok**

---

## Features

- Create, read, update, and delete employees
- Search employees by keyword (name, email, department, position)
- Filter by department or status
- Pagination and sorting on all list endpoints
- Input validation with descriptive error messages
- Global exception handling with consistent error responses
- Clean separation of concerns (Controller → Service → Repository)

---

## Project Structure

```
src/
├── main/
│   ├── java/com/example/employeeapi/
│   │   ├── controller/         # REST endpoints
│   │   ├── service/            # Service interfaces
│   │   ├── serviceImpl/        # Service implementations
│   │   ├── repository/         # JPA repositories
│   │   ├── entity/             # JPA entities
│   │   ├── dto/                # Request/Response DTOs
│   │   ├── mapper/             # Entity <-> DTO conversion
│   │   └── exception/          # Custom exceptions + global handler
│   └── resources/
│       └── application.properties
└── test/
    └── java/com/example/employeeapi/
        └── EmployeeServiceTest.java
```

---

## Getting Started

### Prerequisites

- Java 17+
- Maven 3.6+
- MySQL 8+

### 1. Clone the repository

```bash
git clone https://github.com/your-username/employee-management-api.git
cd employee-management-api
```

### 2. Create the database

```sql
CREATE DATABASE employee_db;
```

### 3. Configure the database

Open `src/main/resources/application.properties` and update:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/employee_db
spring.datasource.username=your_username
spring.datasource.password=your_password
```

### 4. Run the application

```bash
mvn spring-boot:run
```

The API will start on `http://localhost:8080`.

> Hibernate is set to `ddl-auto=update`, so the `employees` table will be created automatically on first run.

---

## API Reference

Base URL: `/api/v1/employees`

### Endpoints

| Method | Endpoint                          | Description                        |
|--------|-----------------------------------|------------------------------------|
| POST   | `/api/v1/employees`               | Create a new employee              |
| GET    | `/api/v1/employees`               | Get all employees (paginated)      |
| GET    | `/api/v1/employees/{id}`          | Get a single employee by ID        |
| PUT    | `/api/v1/employees/{id}`          | Update an employee                 |
| DELETE | `/api/v1/employees/{id}`          | Delete an employee                 |
| GET    | `/api/v1/employees/search`        | Search employees by keyword        |
| GET    | `/api/v1/employees/department/{department}` | Filter by department   |
| GET    | `/api/v1/employees/status/{status}` | Filter by status (ACTIVE, INACTIVE, ON_LEAVE) |

### Pagination Parameters

All list endpoints support these query parameters:

| Parameter | Default | Description              |
|-----------|---------|--------------------------|
| `page`    | `0`     | Page number (0-indexed)  |
| `size`    | `10`    | Number of results        |
| `sortBy`  | `id`    | Field to sort by         |
| `sortDir` | `asc`   | Sort direction: asc/desc |

---

## Example Requests

### Create an employee

```bash
curl -X POST http://localhost:8080/api/v1/employees \
  -H "Content-Type: application/json" \
  -d '{
    "firstName": "Jane",
    "lastName": "Smith",
    "email": "jane.smith@example.com",
    "phoneNumber": "+44 7911 123456",
    "department": "Engineering",
    "position": "Backend Developer",
    "salary": 72000,
    "hireDate": "2024-03-01",
    "status": "ACTIVE"
  }'
```

**Response `201 Created`:**

```json
{
  "success": true,
  "message": "Employee created successfully",
  "data": {
    "id": 1,
    "firstName": "Jane",
    "lastName": "Smith",
    "email": "jane.smith@example.com",
    "phoneNumber": "+44 7911 123456",
    "department": "Engineering",
    "position": "Backend Developer",
    "salary": 72000.00,
    "hireDate": "2024-03-01",
    "status": "ACTIVE",
    "createdAt": "2024-06-15T10:30:00",
    "updatedAt": "2024-06-15T10:30:00"
  },
  "timestamp": "2024-06-15T10:30:00"
}
```

### Search employees

```bash
curl "http://localhost:8080/api/v1/employees/search?keyword=engineering&page=0&size=5"
```

### Get all employees (sorted by salary, descending)

```bash
curl "http://localhost:8080/api/v1/employees?page=0&size=10&sortBy=salary&sortDir=desc"
```

---

## Error Handling

All errors follow the same structure, so clients always know what to expect.

### Validation error (`400`)

```json
{
  "status": 400,
  "error": "Bad Request",
  "message": "Validation failed. Please check the errors below.",
  "path": "/api/v1/employees",
  "timestamp": "2024-06-15T10:30:00",
  "validationErrors": {
    "email": "Please provide a valid email address",
    "salary": "Salary must be greater than 0"
  }
}
```

### Not found (`404`)

```json
{
  "status": 404,
  "error": "Not Found",
  "message": "Employee not found with ID: 99",
  "path": "/api/v1/employees/99",
  "timestamp": "2024-06-15T10:30:00"
}
```

### Duplicate email (`409`)

```json
{
  "status": 409,
  "error": "Conflict",
  "message": "An employee with email 'jane.smith@example.com' already exists",
  "path": "/api/v1/employees",
  "timestamp": "2024-06-15T10:30:00"
}
```

---

## Running Tests

```bash
mvn test
```

The test suite covers the service layer using Mockito — create, fetch, delete, and validation scenarios.

---

## Employee Status Values

| Value      | Meaning              |
|------------|----------------------|
| `ACTIVE`   | Currently employed   |
| `INACTIVE` | No longer active     |
| `ON_LEAVE` | Temporarily on leave |

---

## Notes

- Email addresses are unique across employees
- `hireDate` cannot be set to a future date
- Phone number validation accepts common international formats
- `status` defaults to `ACTIVE` when not provided on creation
