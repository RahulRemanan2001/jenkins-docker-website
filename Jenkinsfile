
pipeline {
    agent any

    stages {

        stage('Checkout Code') {
            steps {
                echo 'Pulling source code from GitHub'
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                echo 'Building Docker image'
                sh 'docker build -t jenkins-docker-website:latest .'
            }
        }

        stage('Stop Old Container') {
            steps {
                echo 'Stopping previous container if running'
                sh '''
                    docker rm -f sample-website || true
                '''
            }
        }

        stage('Deploy Website') {
            steps {
                echo 'Deploying website using Docker Compose'
                sh 'docker compose up -d --build'
            }
        }

        stage('Verify Deployment') {
            steps {
                echo 'Checking Docker container'
                sh 'docker ps'
                sh '''
                    curl -f http://localhost:8081/
                '''
            }
        }
    }

    post {
        success {
            echo 'Website deployed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check Jenkins console output.'
        }
    }
}
