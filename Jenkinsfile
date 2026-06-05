pipeline {
    agent any

    stages {

        stage('Checkout Code') {
            steps {
                git branch: 'main',
                url: 'https://github.com/shivam5049/shivam-docker-app.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                bat 'docker build -t shivam-app:latest .'
            }
        }

        stage('Remove Old Container') {
            steps {
                bat 'docker rm -f shivam-container || exit 0'
            }
        }

        stage('Deploy Container') {
            steps {
                bat 'docker run -d --name shivam-container -p 8085:80 shivam-app:latest'
            }
        }
    }
}