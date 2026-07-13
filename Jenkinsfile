pipeline {
    agent any

    environment {
        IMAGE_NAME = "umapathade22/flask-app"
        IMAGE_TAG = "v${BUILD_NUMBER}"
        NAMESPACE = "multitier"
    }

    stages {

        stage('Checkout Source Code') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/Uma-Pathade/muli-tier-application-with-persistent-storage-and-automated-rollout-.git'
            }
        }

        stage('Verify Tools') {
            steps {
                sh '''
                docker --version
                kubectl version --client
                git --version
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                docker build -t ${IMAGE_NAME}:${IMAGE_TAG} ./app
                '''
            }
        }

        stage('Docker Login') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh '''
                    echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
                    '''
                }
            }
        }

        stage('Push Docker Image') {
            steps {
                sh '''
                docker push ${IMAGE_NAME}:${IMAGE_TAG}
                '''
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                sh """
                kubectl set image deployment/flask-app \
                flask-app=${IMAGE_NAME}:${IMAGE_TAG} \
                -n ${NAMESPACE}
                """
            }
        }

        stage('Verify Rolling Update') {
            steps {
                sh '''
                kubectl rollout status deployment/flask-app -n multitier
                '''
            }
        }

        stage('Smoke Test') {
            steps {
                sh '''
                curl http://127.0.0.1:30080
                '''
            }
        }

        stage('Manual Approval') {
            steps {
                input message: 'Deployment successful. Deploy to Production?'
            }
        }

        stage('Production Deployment') {
            steps {
                echo "Production deployment approved."
            }
        }
    }

    post {

        success {
            echo 'Pipeline executed successfully.'
        }

        failure {
            echo 'Pipeline execution failed.'
        }

        always {
            sh 'docker logout || true'
        }
    }
}
