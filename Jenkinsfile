pipeline {
    agent any

    environment {
        REGISTRY   = 'localhost:5000'
        IMAGE_NAME = 'backend-app'
        IMAGE_TAG  = 'latest'
        NETWORK    = 'app-network'
    }

    tools {
        maven 'Maven'
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/bilel20023/Jenkins-Maven-Homework.git'
            }
        }

        stage('Build & Test Maven') {
            steps {
                sh 'mvn clean package -DskipTests'
            }
        }

        stage('testUnitaires') {
            steps {
                sh 'mvn test -Dtest="*ServiceImplTest" -Dsurefire.failIfNoSpecifiedTests=false'
            }
            post {
                always {
                    junit allowEmptyResults: true, testResults: 'target/surefire-reports/*.xml'
                }
            }
        }

        stage('Docker Build') {
            steps {
                sh "docker build -t ${IMAGE_NAME}:${IMAGE_TAG} ."
            }
        }

        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'registry-credentials',
                                                  usernameVariable: 'REG_USER',
                                                  passwordVariable: 'REG_PASS')]) {
                    sh '''
                        echo "$REG_PASS" | docker login ${REGISTRY} -u "$REG_USER" --password-stdin
                        docker tag ${IMAGE_NAME}:${IMAGE_TAG} ${REGISTRY}/${IMAGE_NAME}:${IMAGE_TAG}
                        docker push ${REGISTRY}/${IMAGE_NAME}:${IMAGE_TAG}
                    '''
                }
            }
        }

        stage('Déploiement MySQL') {
            steps {
                sh '''
                    docker network create ${NETWORK} || true
                    docker rm -f mysql || true
                    docker run -d --name mysql --network ${NETWORK} \
                      -e MYSQL_ROOT_PASSWORD=root \
                      -e MYSQL_DATABASE=test_db \
                      -p 3306:3306 mysql:8
                    sleep 30
                '''
            }
        }

        stage('Déploiement backend-app') {
            steps {
                sh '''
                    docker stop backend-app || true
                    docker rm backend-app || true
                    docker pull ${REGISTRY}/${IMAGE_NAME}:${IMAGE_TAG}
                    docker run -d --name backend-app --network ${NETWORK} -p 8080:8080 \
                      -e SPRING_DATASOURCE_URL=jdbc:mysql://mysql:3306/test_db?createDatabaseIfNotExist=true \
                      -e SPRING_DATASOURCE_USERNAME=root \
                      -e SPRING_DATASOURCE_PASSWORD=root \
                      ${REGISTRY}/${IMAGE_NAME}:${IMAGE_TAG}
                '''
            }
        }

        stage('Vérification') {
            steps {
                sh '''
                    sleep 15
                    docker ps
                    docker logs backend-app
                '''
            }
        }
    }

    post {
        success { echo 'Pipeline CD terminé avec succès' }
        failure { echo 'Échec du pipeline' }
    }
}
