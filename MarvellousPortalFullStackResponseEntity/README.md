# Marvellous Portal – Full Stack ResponseEntity

## Project Overview

Marvellous Portal is a Java Spring Boot application developed to demonstrate full-stack application development and REST API implementation using Spring Boot and MongoDB.

The project focuses on performing CRUD (Create, Read, Update, Delete) operations and handling HTTP responses using Spring's `ResponseEntity`.

## Key Concepts

- Spring Boot application development
- RESTful API development
- MongoDB database integration
- CRUD operations
- ResponseEntity for HTTP response handling
- Java Object-Oriented Programming

## Technologies Used

| Technology | Purpose |
|---|---|
| Java | Backend programming |
| Spring Boot | Application development |
| Spring Web | REST API development |
| Spring Data MongoDB | Database integration |
| MongoDB | NoSQL database |
| Maven | Dependency management |

## ResponseEntity

`ResponseEntity` is used in Spring Boot to control HTTP responses returned by REST API endpoints.

It allows the application to specify:

- HTTP status codes
- Response body
- HTTP headers

This provides better control over API responses.

## CRUD Operations

The application is designed around standard CRUD functionality:

- **Create:** Add new records.
- **Read:** Retrieve existing records.
- **Update:** Modify existing records.
- **Delete:** Remove records.

## Database

The project uses MongoDB for storing application data.

MongoDB provides a flexible document-oriented database structure.

## Getting Started

### Prerequisites

- Java JDK
- IntelliJ IDEA or Visual Studio Code
- MongoDB
- Maven

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/Manmathvyankatkar/Projects.git
   ```

2. Navigate to the project directory:

   ```bash
   cd Projects/MarvellousPortalFullStackResponseEntity
   ```

3. Configure your MongoDB connection in `application.properties`.

4. Build the application:

   ```bash
   mvn clean install
   ```

5. Run the Spring Boot application:

   ```bash
   mvn spring-boot:run
   ```

## Learning Objectives

- Understanding Spring Boot architecture.
- Building REST APIs.
- Integrating MongoDB with Spring Boot.
- Implementing CRUD operations.
- Handling HTTP responses using ResponseEntity.

## Author

**Manmath Vyankatkar**

Computer Science Graduate | Java Developer

GitHub: https://github.com/Manmathvyankatkar
