# CI/CD Pipeline for a Content Management System

A full-stack content-management application packaged for a Jenkins-driven Docker deployment workflow.

## Highlights

- Secure user registration and login with JWT authentication
- Article creation, editing, browsing, and recently viewed articles
- React interface built with Material UI
- Spring Boot REST API with JPA, Flyway migrations, and MySQL
- Dockerfiles for independently building the frontend and backend
- Jenkins pipeline that builds images and deploys the services

## Architecture

```text
React + Material UI  →  Spring Boot REST API  →  MySQL
        │                       │
        └──── Docker / Nginx ───┴──── Docker
                         │
                      Jenkins
```

## Tech stack

| Area | Technologies |
| --- | --- |
| Frontend | React, React Router, Material UI, Axios |
| Backend | Java 17, Spring Boot, Spring Security, JPA |
| Data | MySQL, Flyway |
| Delivery | Docker, Nginx, Jenkins |

## Project structure

```text
frontend/   React application and production Nginx image
backend/    Spring Boot API, database migration, and API tests
Jenkinsfile Docker build and deployment stages
```

## CI/CD workflow

The Jenkins pipeline:

1. Checks out the configured source repository.
2. Builds Docker images for the backend and frontend.
3. Replaces any existing containers.
4. Starts the API on port `8081` and the frontend on port `3000`.

> Before running the pipeline, set the Jenkins checkout URL to this repository if necessary, and configure database and JWT environment values for your deployment.

## Docker builds

```bash
docker build -t cms-backend ./backend
docker build -t cms-frontend ./frontend
```

## API configuration

The backend reads its database and JWT configuration from environment variables. Set deployment-specific values instead of committing secrets:

```text
DB_USERNAME
DB_PASSWORD
JWT_SECRET
```

## Testing

```bash
cd backend
./mvnw test
```

---

Built as a hands-on full-stack and DevOps project demonstrating application delivery from source to running containers.
