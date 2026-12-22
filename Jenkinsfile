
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
    }

    post {
        success {
            emailext(
                to: 'vallurimounika362@gmail.com',
                subject: "SUCCESS: ${env.JOB_NAME} - Build #${env.BUILD_NUMBER}",
                body: """
Hello,

Your Mounika Portfolio CI/CD pipeline completed successfully.

Job: ${env.JOB_NAME}
Build Number: ${env.BUILD_NUMBER}
Build Status: SUCCESS

Website: http://YOUR-EC2-PUBLIC-IP:8085

Regards,
Jenkins
"""
            )
        }

        failure {
            emailext(
                to: 'vallurimounika362@gmail.com',
                subject: "FAILED: ${env.JOB_NAME} - Build #${env.BUILD_NUMBER}",
                body: """
Hello,

Your Mounika Portfolio CI/CD pipeline failed.

Job: ${env.JOB_NAME}
Build Number: ${env.BUILD_NUMBER}
Build Status: FAILURE

Please check the Jenkins Console Output for details.

Regards,
Jenkins
"""
            )
        }
    }
}
