pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps {
                echo 'Simulating checkout...'
            }
        }
        stage('Build') {
            steps {
                sh 'echo "Building project..."'
                sh 'sleep 2'
            }
        }
        stage('Test') {
            steps {
                sh 'echo "Running tests..."'
                sh 'sleep 1'
            }
        }
    }
    post {
        always {
            echo "Build completed with status: ${currentBuild.result ?: 'SUCCESS'}"
        }
    }
}
