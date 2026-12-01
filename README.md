# Spring Boot DevOps : pipeline CD avec Jenkins

Pipeline Jenkins automatisant le build, la publication et le déploiement
d'une application Spring Boot conteneurisée avec MySQL.

## Pipeline

Git -> Jenkins -> Build Maven -> Docker Build -> Docker Push -> MySQL -> backend-app -> Vérification

## Stages du Jenkinsfile

1. Checkout : récupération du code depuis GitHub
2. Build & Test Maven : `mvn clean package -DskipTests`
3. Docker Build : `docker build -t backend-app:latest .`
4. Docker Push : publication dans le registre privé `localhost:5000` (credentials Jenkins `registry-credentials`)
5. Déploiement MySQL : conteneur `mysql` (mysql:8, base `test_db`)
6. Déploiement backend-app : suppression de l'ancien conteneur, `docker pull`, `docker run`
7. Vérification : `docker ps` et `docker logs backend-app`

## Prérequis

- Docker, Java 17, Maven, Jenkins (WSL)
- Registre privé : `docker run -d -p 5000:5000 --restart=always --name registry registry:2`
- Credential Jenkins `registry-credentials` (Username with password)

## Accès

Application : http://localhost:8080
