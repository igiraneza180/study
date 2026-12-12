
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/igiraneza180/juice-shop.git'
            }
        }

        stage('Check Docker') {
            steps {
                sh 'docker --version'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t juice-shop-ci:latest .'
            }
        }

        stage('Deploy Application') {
            steps {
                sh '''
                    docker rm -f juice-shop-ci || true
                    docker run -d \
                      --name juice-shop-ci \
                      --restart unless-stopped \
                      -p 3001:3000 \
                      juice-shop-ci:latest
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh 'docker ps --filter name=juice-shop-ci'
            }
        }
    }
}
