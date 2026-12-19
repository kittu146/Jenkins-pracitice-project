
pipeline {
    agent any

    tools {
        maven 'maven'
    }

    environment {
        IMAGE_NAME = 'spring-app'
        CONTAINER_NAME = 'spring-app-container'
        APP_PORT = '8085'
    }

    stages {

        stage('Check Workspace') {
            steps {
                bat 'echo Current directory:'
                bat 'cd'
                bat 'echo Workspace files:'
                bat 'dir'
                bat 'echo Searching for pom.xml:'
                bat 'dir /s /b pom.xml'
            }
        }

        stage('Build JAR') {
            steps {
                bat 'mvn clean package -DskipTests'
            }
        }

        stage('Build Docker Image') {
            steps {
                bat 'docker build -t spring-app .'
            }
        }

        stage('Run Docker Container') {
            steps {
                script {
                    echo 'Removing old container if it exists...'

                    bat 'docker rm -f spring-app-container 2>NUL || exit /b 0'

                    echo 'Starting new Docker container...'

                    bat "docker run -d --name ${CONTAINER_NAME} -p ${APP_PORT}:8081 ${IMAGE_NAME}"
                }
            }
        }

        stage('Show Container Status') {
            steps {
                echo 'Current Docker containers:'
                bat 'docker ps -a --filter name=spring-app-container'
            }
        }
    }

    post {
        success {
            echo 'Spring Boot container deployed successfully.'
        }

        failure {
            echo 'Something went wrong with the deployment.'
        }

        always {
            echo 'Pipeline finished. Check logs above for final status.'
        }
    }
}
