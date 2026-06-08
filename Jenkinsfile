pipeline {
    agent any

    environment {
        DOCKER_IMAGE = 'dinakar7785/myapp'
        DOCKER_TAG = 'latest'
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Code checked out successfully'
            }
        }

        stage('Build Docker Image') {
            steps {
                echo 'Building Docker image...'
                sh 'docker build -t ${DOCKER_IMAGE}:${DOCKER_TAG} .'
            }
        }

        stage('Verify Image') {
            steps {
                echo 'Verifying image exists...'
                sh 'docker images ${DOCKER_IMAGE}'
            }
        }

        stage('Run Container') {
            steps {
                echo 'Running container to test...'
                sh 'docker run ${DOCKER_IMAGE}:${DOCKER_TAG}'
            }
        }

        stage('Push to Docker Hub') {
            steps {
                echo 'Pushing image to Docker Hub...'
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh 'echo $DOCKER_PASS | docker login -u $DOCKER_USER --password-stdin'
                    sh 'docker push ${DOCKER_IMAGE}:${DOCKER_TAG}'
                    sh 'echo Push successful!'
                }
            }
        }
    }

    post {
        success {
            echo 'SUCCESS! Image pushed to Docker Hub!'
        }
        failure {
            echo 'FAILED! Check the logs above.'
        }
    }
}