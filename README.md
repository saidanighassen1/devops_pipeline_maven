# Backend - Pipeline CI/CD avec Jenkins

Application Spring Boot conteneurisee, deployee par un pipeline Jenkins.

## Structure
- `backend/` : projet Spring Boot (pom.xml, Dockerfile, Jenkinsfile)

## Pipeline
Git -> Jenkins -> Build & Test Maven -> Docker Build -> Docker Push -> Deploiement MySQL -> Deploiement backend-app -> Verification

## Conteneurs
- registry : registre Docker prive (localhost:5000)
- mysql : MySQL 8
- backend-app : Spring Boot (port 8081)
