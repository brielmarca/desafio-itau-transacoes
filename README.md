<h1 align="center">Desafio Itaú Transações</h1>

<h3 align="center">Backend Technical Challenge · REST API · Transactions & Statistics</h3>

<p align="center">
  <img src="https://img.shields.io/badge/Java-21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java 21" />
  <img src="https://img.shields.io/badge/Spring%20Boot-4.1.0-6DB33F?style=for-the-badge&logo=springboot&logoColor=white" alt="Spring Boot" />
  <img src="https://img.shields.io/badge/REST-API-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="REST API" />
  <img src="https://img.shields.io/badge/OpenAPI-Swagger-85EA2D?style=for-the-badge&logo=swagger&logoColor=black" alt="OpenAPI Swagger" />
  <img src="https://img.shields.io/badge/Docker-Containers-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
</p>

> REST API built for the Itaú Unibanco backend technical challenge: it receives and removes in-memory transactions and calculates statistics for transactions within a time window.

---

## Overview

The application exposes endpoints to create transactions, clear all stored transactions, and query aggregated statistics (count, sum, average, minimum and maximum) for the current time window. It follows the challenge contract strictly, including HTTP status codes and validation rules.

## Main Features

- Create a transaction with validation (`201`, `400` or `422` responses)
- Delete all stored transactions
- Transaction statistics for the current time window
- Health check with Spring Boot Actuator
- Interactive API documentation with OpenAPI / Swagger UI
- Automated tests with JUnit Jupiter, Spring Boot Test and MockMvc
- Multi-stage Docker image (JDK 21 build, JRE 21 runtime, non-root user)

## Technology Stack

### Backend

<p align="center">
  <img src="https://img.shields.io/badge/Java-21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java 21" />
  <img src="https://img.shields.io/badge/Spring%20Boot-4.1.0-6DB33F?style=for-the-badge&logo=springboot&logoColor=white" alt="Spring Boot" />
  <img src="https://img.shields.io/badge/Spring%20Web-MVC-6DB33F?style=for-the-badge&logo=spring&logoColor=white" alt="Spring Web MVC" />
  <img src="https://img.shields.io/badge/Maven-Wrapper-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white" alt="Maven Wrapper" />
</p>

### Database / Infrastructure

<p align="center">
  <img src="https://img.shields.io/badge/Storage-In--Memory-6f42c1?style=for-the-badge" alt="In-memory storage" />
  <img src="https://img.shields.io/badge/Docker-Containers-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
</p>

### Security / Integrations

<p align="center">
  <img src="https://img.shields.io/badge/OpenAPI-Swagger-85EA2D?style=for-the-badge&logo=swagger&logoColor=black" alt="OpenAPI Swagger" />
  <img src="https://img.shields.io/badge/Spring%20Boot-Actuator-6DB33F?style=for-the-badge&logo=springboot&logoColor=white" alt="Spring Boot Actuator" />
  <img src="https://img.shields.io/badge/JUnit-Tests-25A162?style=for-the-badge&logo=junit5&logoColor=white" alt="JUnit" />
</p>

## Architecture

```text
Client ──► Spring Web MVC (REST controllers) ──► Service layer ──► In-memory transaction store
                                                      │
                                                      └──► Statistics calculation (time window)
```

## API Endpoints

| Method | Endpoint | Description | Responses |
|---|---|---|---|
| `POST` | `/transacao` | Validate and store a transaction | 201, 400 or 422 |
| `DELETE` | `/transacao` | Remove all transactions | 200 |
| `GET` | `/estatistica` | Statistics for the current time window | 200 |
| `GET` | `/actuator/health` | Application health | 200 |
| `GET` | `/v3/api-docs` | OpenAPI specification (JSON) | 200 |
| `GET` | `/swagger-ui/index.html` | Interactive API documentation | 200 |

## How to Run

Requirements: JDK 21 for local execution, or Docker for container execution. Maven does not need to be installed — the project includes the Maven Wrapper.

```bash
./mvnw spring-boot:run
```

The application starts at `http://localhost:8080`. The root `/` intentionally has no endpoint and returns 404, per the challenge contract.

Run the tests:

```bash
./mvnw test
```

Build and package:

```bash
./mvnw clean package
```

With Docker:

```bash
docker build -t desafio-itau-transacoes .
docker run --rm -p 8080:8080 desafio-itau-transacoes
```

## Status

Completed technical challenge solution, with automated tests and Docker support.

## License

This project was developed as a technical challenge solution. No license is granted for reuse without permission.

## Contact

[Portfolio](https://brielmarca-portfolio.pages.dev/) | [LinkedIn](https://www.linkedin.com/in/gabrielmarca/) | [GitHub](https://github.com/brielmarca) | [Email](mailto:brielmarcacontact@gmail.com)
