pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git url: 'https://github.com/akshitavidiyala/jenkins-setup.git', branch: 'main'
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'mvn install -DskipTests'
            }
        }

        stage('Build & Test') {
            steps {
                sh 'mvn test'
            }
        }

        stage('Archive Artifact') {
            steps {
                archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
            }
        }
    }

    post {
        success {
            echo 'Pipeline executed successfully!'
        }
        failure {
            echo 'Pipeline failed!'
        }
    }
}


