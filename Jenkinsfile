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
    
        // Security Scanning — added by Takumo
        stage('Security Scan') {
            steps {
                withSonarQubeEnv('sonarqube') {
                    sh 'sonar-scanner -Dsonar.projectKey=${env.JOB_NAME} -Dsonar.sources=.'
                }
            }
        }

        // Secret Scanning — added by Takumo
        stage('Secret Scan') {
            steps {
                sh '''
                    docker run --rm -v "$PWD:/src" trufflesecurity/trufflehog:latest filesystem /src --only-verified --fail
                    docker run --rm -v "$PWD:/src" zricethezav/gitleaks:latest detect --source /src --no-git
                '''
            }
        }

        // Dependency Scanning — added by Takumo
        stage('Dependency Scan') {
            steps {
                dependencyCheck additionalArguments: '''
                    --scan .
                    --format HTML
                    --format JSON
                    --prettyPrint
                ''', odcInstallation: 'dependency-check'
                dependencyCheckPublisher pattern: 'dependency-check-report.json'
            }
        }

        // Code Scanning — added by Takumo
        stage('Code Analysis') {
            steps {
                withSonarQubeEnv('sonarqube') {
                    sh 'sonar-scanner -Dsonar.projectKey=${env.JOB_NAME} -Dsonar.sources=.'
                }
                waitForQualityGate abortPipeline: true
            }
        }

        // Approval Gate — added by Takumo
        stage('Approval') {
            steps {
                input message: 'Deploy to production?', submitter: 'admin,release-managers'
            }
        }
    }
    post {
        always {
            echo "Build completed with status: ${currentBuild.result ?: 'SUCCESS'}"
        }
    }
}
