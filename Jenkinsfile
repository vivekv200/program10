
pipeline {
    agent any

    environment {
        DOCKER_IMAGE = "vivekv200/program10"
        DOCKER_TAG = "latest"
        DOCKER_PATH = "C:\\Users\\vivek v\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin"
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
                    set "PATH=%DOCKER_PATH%;%PATH%"

                    docker --version

                    docker info

                    echo Docker is available!
                '''
            }
        }

        stage('3. Build & Tag Docker Image') {
            steps {
                echo 'Building Docker image...'

                bat '''
                    set "PATH=%DOCKER_PATH%;%PATH%"

                    docker build -t %DOCKER_IMAGE%:%DOCKER_TAG% .
                '''
            }
        }

        stage('4. Push Image to Registry') {
            steps {
                echo 'Pushing Docker image to Docker Hub...'

                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    bat '''
                        set "PATH=%DOCKER_PATH%;%PATH%"

                        echo Logging into Docker Hub...

                        echo %DOCKER_PASS% | docker login -u %DOCKER_USER% --password-stdin

                        docker push %DOCKER_IMAGE%:%DOCKER_TAG%

                        docker logout
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Jenkins pipeline executed successfully!'
        }

        failure {
            echo 'FAILURE: Check Console Output for the error.'
        }

        always {
            echo 'Jenkins pipeline execution completed.'
        }
    }
}
