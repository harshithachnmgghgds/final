
pipeline {
    agent any

    environment {
        REGISTRY = "localhost:50000"
        IMAGE_NAME = "abh-app"

        DOCKER_CMD = "C:/Users/Chandana/AppData/Local/Programs/DockerDesktop/resources/bin/docker.exe"

        PYTHON_CMD = "C:/Users/Chandana/AppData/Local/Programs/Python/Python313/python.exe"
    }

    stages {

        stage('1. Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('2. Application Build & Test') {
            steps {
                bat "\"${PYTHON_CMD}\" app.py"
            }
        }

        stage('3. Build & Tag Docker Image') {
            steps {
                bat "\"${DOCKER_CMD}\" build -t ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} ."
            }
        }

        stage('4. Push Image to Registry') {
            steps {
                bat "\"${DOCKER_CMD}\" push ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER}"
            }
        }
    }

    post {
        success {
            echo "Pipeline succeeded!"
            echo "Image: ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER}"
        }

        failure {
            echo "Pipeline failed. Check Console Output."
        }
    }
}
