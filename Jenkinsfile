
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
                echo 'Checking out source code from GitHub...'
                checkout scm
            }
        }

        stage('2. Application Build & Test') {
            steps {
                echo 'Checking Python installation...'

                bat '''
                    where python
                    python --version
                    python app.py
                '''
            }
        }

        stage('3. Build & Tag Docker Image') {
            steps {
                echo 'Building Docker image...'

                bat '''
                    docker --version
                    docker build -t %REGISTRY%/%IMAGE_NAME%:%IMAGE_TAG% .
                '''
            }
        }

        stage('4. Push Image to Registry') {
            steps {
                echo 'Pushing Docker image to local registry...'

                bat '''
                    docker push %REGISTRY%/%IMAGE_NAME%:%IMAGE_TAG%
                '''
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Jenkins pipeline completed successfully!'
        }

        failure {
            echo 'ERROR: Jenkins pipeline failed. Check Console Output.'
        }

        always {
            echo 'Jenkins pipeline execution finished.'
        }
    }
}
