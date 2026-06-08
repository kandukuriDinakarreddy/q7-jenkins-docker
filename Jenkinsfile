pipeline{
    agent any
      stages {
        stage('Checkout') {
            steps {
                echo 'Code checked out successfully'
            }
        }

        stage('Build Docker Image') {
            steps {
                echo 'Building Docker image...'
                sh 'docker build -t myapp:latest .'
            }
        }

        stage('Verify Image') {
            steps {
                echo 'Verifying image exists...'
                sh 'docker images myapp'
            }
        }

        stage('Run Container') {
            steps {
                echo 'Running container...'
                sh 'docker run myapp:latest'
            }
        }
    }

    post {
        success {
            echo 'SUCCESS! Docker image built successfully!'
        }
        failure {
            echo 'FAILED! Check the logs above.'
        }
    }
}
EOF