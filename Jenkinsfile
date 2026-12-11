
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
                bat '"C:\\Users\\Chaitra\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" --version'
                bat '"C:\\Users\\Chaitra\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" build -t employee-portal:v1 .'
            }
        }

        stage('Check Docker Image') {
            steps {
                bat '"C:\\Users\\Chaitra\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" images'
            }
        }
    }
}
