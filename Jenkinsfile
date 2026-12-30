
pipeline {
    agent {
        label 'k8s-agent'
    }

    environment {
        DOCKERHUB_CREDENTIALS = credentials('dockerhub-cred')
        IMAGE_NAME = 'keerthikarinthalam/project:latest'
    }

    stages {

        stage('Git Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build and Push Docker Image') {
            steps {
                sh 'sudo docker build -t $IMAGE_NAME .'

                sh 'echo "$DOCKERHUB_CREDENTIALS_PSW" | sudo docker login -u "$DOCKERHUB_CREDENTIALS_USR" --password-stdin'

                sh 'sudo docker push $IMAGE_NAME'

                sh 'sudo docker logout'
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                sh 'kubectl delete deploy website-deployment'
                sh 'kubectl apply -f deploy.yaml'
                sh 'kubectl apply -f service.yaml'

                sh 'kubectl rollout status deployment/website-deployment'
            }
        }
    }
}
