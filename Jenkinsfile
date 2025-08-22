pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/<your-username>/flask-docker-jenkins.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t flask-app .'
            }
        }

        stage('Run Container') {
            steps {
                sh '''
                    docker rm -f flask-app || true
                    docker run -d -p 5005:5000 --name flask-app flask-app
                '''
            }
        }
    }

    post {
        success {
            echo "App is deployed successfully! Visit http://172.18.224.32:5000"
        }
        failure {
            echo "Build/Deploy failed!"
        }
    }
}
