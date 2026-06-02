pipeline {
    agent any

    environment {
        IMAGE_NAME = "github-jenkins-app"
        CONTAINER_NAME = "github-jenkins-app"
        HOST_PORT = "8082"
        CONTAINER_PORT = "5000"
        // Mac: Jenkins agent'in docker CLI bulabilmesi icin
        PATH = "/usr/local/bin:/opt/homebrew/bin:/Applications/Docker.app/Contents/Resources/bin:${env.PATH}"
    }

    stages {
        stage("Checkout") {
            steps {
                checkout scm
            }
        }

        stage("Docker Build") {
            steps {
                sh "docker build -t ${IMAGE_NAME}:${BUILD_NUMBER} -t ${IMAGE_NAME}:latest ."
            }
        }

        stage("Docker Run") {
            steps {
                sh """
                    docker stop ${CONTAINER_NAME} 2>/dev/null || true
                    docker rm ${CONTAINER_NAME} 2>/dev/null || true
                    docker run -d --name ${CONTAINER_NAME} -p ${HOST_PORT}:${CONTAINER_PORT} ${IMAGE_NAME}:latest
                """
            }
        }

        stage("Health Check") {
            steps {
                sh """
                    sleep 3
                    curl -fsS http://localhost:${HOST_PORT}/ > /dev/null
                """
            }
        }
    }

    post {
        success {
            echo "Uygulama http://localhost:${HOST_PORT} uzerinde calisiyor (container icinde port ${CONTAINER_PORT})."
        }
        failure {
            sh "docker logs ${CONTAINER_NAME} 2>/dev/null || true"
        }
    }
}
