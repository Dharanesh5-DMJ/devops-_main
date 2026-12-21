# Simple DevOps Web Application

A small Java 17 + Spring Boot application for practicing a GitHub → Jenkins → Maven → SonarQube → Docker CI/CD pipeline.

## Endpoints

- `GET /` — returns a welcome message and application details as JSON.
- `GET /health` — returns `{"status":"UP"}`.

## Build and test

```bash
mvn clean test
mvn clean package
```

## Run locally

```bash
java -jar target/simple-devops-webapp-1.0.0.jar
```

Open `http://localhost:8080/` or `http://localhost:8080/health`.

## Build and run with Docker

```bash
mvn clean package
docker build -t simple-devops-webapp:1.0 .
docker run -d --name simple-devops-webapp -p 8080:8080 simple-devops-webapp:1.0
```

Then open `http://localhost:8080/`.

This project is a learning/demo application and does not contain credentials or secrets.
