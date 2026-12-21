pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/Mounikavalluri3033/MounikaPortfolio.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t mounika-portfolio:latest .'
            }
        }

        stage('Stop Old Container') {
            steps {
                sh 'docker rm -f mounika-portfolio || true'
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    docker run -d \
                    --name mounika-portfolio \
                    -p 8085:80 \
                    mounika-portfolio:latest
                '''
            }
        }

        stage('Verify') {
            steps {
                sh 'curl -I http://localhost:8085'
            }
        }
    }
}
