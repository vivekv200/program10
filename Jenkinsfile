
pipeline {
    agent any

    environment {
        IMAGE_NAME = "program10"
        IMAGE_TAG = "latest"
        REGISTRY = "localhost:5000"
    }

    stages {

        stage('1. Checkout Code') {
            steps {
                echo 'Checking out code from GitHub...'
                checkout scm
            }
        }

        stage('2. Application Build & Test') {
            steps {
                echo 'Checking Docker availability...'

                bat '''
                    docker --version
                    docker info
                '''

                echo 'Testing Python application using Docker...'

                bat '''
                    docker run --rm ^
                    -v "%WORKSPACE%:/app" ^
                    -w /app ^
                    python:3.12-slim ^
                    python --version
                '''

                bat '''
                    docker run --rm ^
                    -v "%WORKSPACE%:/app" ^
                    -w /app ^
                    python:3.12-slim ^
                    python -m py_compile app.py
                '''
            }
        }

        stage('3. Build & Tag Docker Image') {
            steps {
                echo 'Building Docker image...'

                bat '''
                    docker build -t %IMAGE_NAME%:%IMAGE_TAG% .
                    docker tag %IMAGE_NAME%:%IMAGE_TAG% %REGISTRY%/%IMAGE_NAME%:%IMAGE_TAG%
                '''
            }
        }

        stage('4. Push Image to Registry') {
            steps {
                echo 'Checking local registry...'

                bat '''
                    docker ps -a
                '''

                echo 'Pushing image to local registry...'

                bat '''
                    docker push %REGISTRY%/%IMAGE_NAME%:%IMAGE_TAG%
                '''
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: All Jenkins pipeline stages completed!'
        }

        failure {
            echo 'FAILURE: Check Console Output for the error.'
        }

        always {
            echo 'Jenkins pipeline execution completed.'
        }
    }
}
