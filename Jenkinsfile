pipeline {

    agent any

    environment {
        AWS_REGION = 'ap-south-2'
        ECR_REPOSITORY = 'jenkins-docker-website'
        IMAGE_NAME = 'jenkins-docker-website'
    }

    stages {

        stage('Checkout Source Code') {
            steps {
                echo 'Downloading source code from GitHub'
                checkout scm
            }
        }

        stage('Validate HTML') {
            steps {
                echo 'Checking website files'

                sh '''
                    test -f index.html
                    test -f Dockerfile
                    grep -qi '<html' index.html
                    echo "HTML validation successful"
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                echo 'Building Docker image'

                sh '''
                    docker build \
                    -t ${IMAGE_NAME}:${BUILD_NUMBER} .
                '''
            }
        }

        stage('Docker Smoke Test') {
            steps {
                echo 'Testing Docker image'

                sh '''
                    docker run -d \
                    --name website-test-${BUILD_NUMBER} \
                    -p 18080:80 \
                    ${IMAGE_NAME}:${BUILD_NUMBER}

                    sleep 3

                    curl -f http://127.0.0.1:18080/

                    docker rm -f website-test-${BUILD_NUMBER}
                '''
            }
        }

        stage('Configure ECR') {
            steps {
                script {
                    def accountId = sh(
                        script: 'aws sts get-caller-identity --query Account --output text',
                        returnStdout: true
                    ).trim()

                    env.ECR_REGISTRY =
                        "${accountId}.dkr.ecr.${AWS_REGION}.amazonaws.com"

                    env.ECR_IMAGE =
                        "${ECR_REGISTRY}/${ECR_REPOSITORY}"

                    echo "ECR Registry: ${ECR_REGISTRY}"
                }
            }
        }

        stage('ECR Authentication') {
            steps {
                echo 'Authenticating Docker with Amazon ECR'

                sh '''
                    aws ecr get-login-password \
                    --region ${AWS_REGION} | \
                    docker login \
                    --username AWS \
                    --password-stdin ${ECR_REGISTRY}
                '''
            }
        }

        stage('Tag Docker Image') {
            steps {
                echo 'Tagging Docker image'

                sh '''
                    docker tag \
                    ${IMAGE_NAME}:${BUILD_NUMBER} \
                    ${ECR_IMAGE}:${BUILD_NUMBER}

                    docker tag \
                    ${IMAGE_NAME}:${BUILD_NUMBER} \
                    ${ECR_IMAGE}:latest
                '''
            }
        }

        stage('Push Image to ECR') {
            steps {
                echo 'Pushing Docker image to Amazon ECR'

                sh '''
                    docker push ${ECR_IMAGE}:${BUILD_NUMBER}
                    docker push ${ECR_IMAGE}:latest
                '''
            }
        }

    }

    post {
        success {
            echo 'SUCCESS: Docker image pushed to Amazon ECR!'
        }

        failure {
            echo 'FAILED: Check Jenkins console output.'
        }

        always {
            sh '''
                docker logout ${ECR_REGISTRY} 2>/dev/null || true
            '''
        }
    }
}
