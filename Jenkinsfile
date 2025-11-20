pipeline {
    agent any

    environment {
        DOCKER_IMAGE = "flask-mysql-app:latest"
        CONTAINER_NAME = "flask-app"
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out code from Git...'
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                echo 'Building Docker image...'
                sh "docker build -t ${DOCKER_IMAGE} ."
            }
        }

        stage('Stop Old Container') {
            steps {
                echo 'Stopping previous container (if any)...'
                sh """
                docker stop ${CONTAINER_NAME} || true
                docker rm ${CONTAINER_NAME} || true
                """
            }
        }

        stage('Run Container') {
            steps {
                echo 'Running Docker container...'
                sh """
                docker run -d -p 5000:5000 --name ${CONTAINER_NAME} ${DOCKER_IMAGE}
                """
            }
        }

        stage('Test Deployment') {
            steps {
                echo 'Testing if the app is running...'
                sh "curl -f http://localhost:5000 || exit 1"
            }
        }

    }

    post {
        success {
            echo "Deployment successful!"
        }
        failure {
            echo "Deployment failed!"
        }
    }
}

