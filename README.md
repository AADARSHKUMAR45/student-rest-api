# Student REST API

A RESTful API built with Spring Boot and MySQL for managing student records.

## Tech Stack
- Spring Boot 3.5
- Spring Data JPA
- MySQL
- REST API

## Endpoints
| Method | URL | Description |
|--------|-----|-------------|
| GET | /students | Get all students |
| GET | /students/{id} | Get student by ID |
| POST | /students | Add new student |
| PUT | /students/{id} | Update student |
| DELETE | /students/{id} | Delete student |

## Setup
1. Create MySQL database: `CREATE DATABASE studentdb;`
2. Update `application.properties` with your MySQL credentials
3. Run `DemoApplication.java`
4. API runs on `http://localhost:8080`
