pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'GitHub checkout successful'
            }
        }

        stage('Build Docker Image') {
            steps {
                bat 'docker --version'
                bat 'docker build -t employee-portal:v1 .'
            }
        }

        stage('Check Docker Image') {
            steps {
                bat 'docker images'
            }
        }
    }
}
