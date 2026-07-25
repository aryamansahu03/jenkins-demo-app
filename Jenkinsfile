pipeline {

    agent any

    environment {
        IMAGE_NAME = "aryaman571/jenkins-demo-app:v1"
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out source code'
            }
        }


        stage('Build Docker Image') {
            steps {
                sh '''
                docker build -t $IMAGE_NAME .
                '''
            }
        }


        stage('Docker Login') {
            steps {
                sh '''
                docker login -u aryaman571 -p $DOCKER_PASSWORD
                '''
            }
        }


        stage('Push Docker Image') {
            steps {
                sh '''
                docker push $IMAGE_NAME
                '''
            }
        }


        stage('Deploy to EKS') {
            steps {
                sh '''
                kubectl apply -f deployment.yaml
                kubectl apply -f service.yaml
                '''
            }
        }


        stage('Verify Deployment') {
            steps {
                sh '''
                kubectl get pods
                kubectl get svc
                '''
            }
        }

    }
}
