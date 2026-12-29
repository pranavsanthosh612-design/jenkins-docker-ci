pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build -t jenkins-docker-ci:${BUILD_NUMBER} .
                '''
            }
        }
    }

    post {
        failure {
            echo 'Pipeline failed!'
            emailext(
                subject: "FAILED: ${JOB_NAME} - Build #${BUILD_NUMBER}",
                body: "The Jenkins pipeline has failed. Check the Jenkins console output for details.",
                to: "pranavsanthosh612@gmail.com"
            )
        }

        success {
            echo 'Pipeline completed successfully!'
        }
    }
}
