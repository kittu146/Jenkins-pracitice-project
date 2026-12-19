pipeline {
    agent any

    tools {
        maven 'maven'
    }

    environment {
        IMAGE_NAME = 'spring-app'
        CONTAINER_NAME = 'spring-app-container'
        APP_PORT = '8083'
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
                bat 'cd spring_jenkins_mysql_docker-main && mvn clean package -DskipTests'
            }
        }

        stage('Build Docker Image') {
            steps {
                bat 'cd spring_jenkins_mysql_docker-main && docker build -f src/main/resources/Dockerfile -t %IMAGE_NAME% .'
            }
        }

        stage('Run Docker Container If Not Running') {
            steps {
                script {

                    def isRunning = bat(
                        script: '@docker ps -q -f "name=^${CONTAINER_NAME}$"',
                        returnStdout: true
                    ).trim()

                    if (isRunning) {

                        echo "Container '${CONTAINER_NAME}' is already running. Skipping run."

                    } else {

                        def exists = bat(
                            script: '@docker ps -a -q -f "name=^${CONTAINER_NAME}$"',
                            returnStdout: true
                        ).trim()

                        if (exists) {
                            echo "Container exists but is not running. Removing it..."
                            bat "docker rm ${CONTAINER_NAME}"
                        }

                        echo "Starting new Docker container..."

                        bat "docker run -d --name ${CONTAINER_NAME} -p ${APP_PORT}:8081 ${IMAGE_NAME}"
                    }
                }
            }
        }

        stage('Show Container Status') {
            steps {
                echo "Current Docker containers:"
                bat "docker ps -a --filter name=${CONTAINER_NAME}"
            }
        }
    }

    post {

        success {
            echo "Spring Boot container is handled successfully."
        }

        failure {
            echo "Something went wrong with the deployment."
        }

        always {
            echo "Pipeline finished. Check logs above for final status."
        }
    }
}