pipeline {
    agent any

    options {
        disableConcurrentBuilds()
    }

    environment {
        REGISTRY = 'localhost:5000'
        IMAGE_NAME = 'backend-app'
        BACKEND_PORT = '18080'
    }

    stages {
        stage('Build') {
            steps {
                script {
                    env.PATH = "${tool 'Maven'}/bin:${env.PATH}"
                }
                sh 'mvn clean compile'
            }
        }

        stage('Tests unitaires') {
            steps {
                sh 'mvn test'
            }
            post {
                always {
                    junit 'target/surefire-reports/*.xml'
                }
            }
        }

        stage('Package') {
            steps {
                sh 'mvn package -DskipTests'
                sh 'test -s target/backend-1.0.0.jar'
                archiveArtifacts artifacts: 'target/backend-1.0.0.jar', fingerprint: true
            }
        }

        stage('Docker Build') {
            steps {
                script {
                    env.IMAGE_TAG = sh(script: '''
                        printf '%s-%s' "$BUILD_TAG" "$(git rev-parse --short=12 HEAD)" |
                            tr '[:upper:]' '[:lower:]' | tr -c 'a-z0-9_.-' '-' | cut -c1-126
                    ''', returnStdout: true).trim()
                    env.BACKEND_IMAGE = "${env.REGISTRY}/${env.IMAGE_NAME}:${env.IMAGE_TAG}"
                }
                sh 'docker build -t "$IMAGE_NAME:$IMAGE_TAG" .'
            }
        }

        stage('Docker Push') {
            steps {
                withCredentials([
                    usernamePassword(credentialsId: 'registry-credentials',
                        usernameVariable: 'REG_USER', passwordVariable: 'REG_PASS')
                ]) {
                    sh '''#!/bin/sh
set -eu
export DOCKER_CONFIG="$(mktemp -d)"
trap 'rm -f "$DOCKER_CONFIG/config.json"; rmdir "$DOCKER_CONFIG"' EXIT
printf '%s\\n' "$REG_PASS" | docker login "$REGISTRY" -u "$REG_USER" --password-stdin
docker tag "$IMAGE_NAME:$IMAGE_TAG" "$BACKEND_IMAGE"
docker push "$BACKEND_IMAGE"
'''
                }
            }
        }

        stage('Deploy with Docker Compose') {
            steps {
                sh '''#!/bin/sh
set -eu
umask 077
secret_dir="$HOME/.config/jenkins-maven-homework-compose"
mkdir -p "$secret_dir"
secret_file="$secret_dir/mysql.env"
exec 9>"$secret_dir/init.lock"
flock 9
if [ ! -s "$secret_file" ]; then
    if docker volume inspect jenkins-maven-homework-compose_mysql-data >/dev/null 2>&1; then
        echo "Le volume existe déjà. Restaurer le fichier d'identifiants avant le déploiement." >&2
        exit 1
    fi
    temporary_file=$(mktemp "$secret_dir/mysql.XXXXXX")
    {
        printf 'MYSQL_PASSWORD=%s\\n' "$(openssl rand -hex 24)"
        printf 'MYSQL_ROOT_PASSWORD=%s\\n' "$(openssl rand -hex 24)"
    } > "$temporary_file"
    mv "$temporary_file" "$secret_file"
fi
export COMPOSE_ENV_FILES="$secret_file"
docker compose config --quiet
docker compose up -d
'''
            }
        }

        stage('Verify') {
            steps {
                timeout(time: 4, unit: 'MINUTES') {
                    sh '''#!/bin/sh
set -eu
export COMPOSE_ENV_FILES="$HOME/.config/jenkins-maven-homework-compose/mysql.env"
url="http://127.0.0.1:$BACKEND_PORT/entreprise/all"
ready=0
for attempt in $(seq 1 30); do
    if status=$(curl --noproxy '*' -fsS --connect-timeout 2 --max-time 4 \
        "$url" -o /dev/null -w '%{http_code}' 2>/dev/null) && [ "$status" = 200 ]; then
        ready=1
        break
    fi
    sleep 3
done
docker compose ps
docker ps --filter label=com.docker.compose.project=jenkins-maven-homework-compose
docker logs --tail 45 "$(docker compose ps -aq mysql)"
docker logs --tail 65 "$(docker compose ps -aq backend)"
test "$ready" -eq 1
expected=$(docker image inspect --format '{{.Id}}' "$BACKEND_IMAGE")
actual=$(docker inspect --format '{{.Image}}' "$(docker compose ps -q backend)")
test "$actual" = "$expected"
printf 'HTTP 200 sur %s avec %s\\n' "$url" "$BACKEND_IMAGE"
'''
                }
            }
        }
    }
}
