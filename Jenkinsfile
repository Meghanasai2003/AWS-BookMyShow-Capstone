pipeline {
    agent any

    environment {
        AWS_REGION = 'us-east-1'
        ECR_REGISTRY = '259887029456.dkr.ecr.us-east-1.amazonaws.com'
        ECR_REPO = 'bookmyshow'
        IMAGE_TAG = "build-${BUILD_NUMBER}"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Docker Build') {
            steps {
                sh '''
                docker build -t bookmyshow:$IMAGE_TAG bookmyshow-app
                '''
            }
        }

        stage('Application Smoke Test') {
            steps {
                sh '''
                CONTAINER=$(docker run -d -p 127.0.0.1::80 bookmyshow:$IMAGE_TAG)
                trap 'docker rm -f "$CONTAINER"' EXIT
                PORT=$(docker port "$CONTAINER" 80/tcp | head -1 | cut -d: -f2)
                curl --fail --retry 10 --retry-connrefused --retry-delay 2 http://127.0.0.1:$PORT/
                '''
            }
        }

        stage('Push to AWS ECR') {
            steps {
                sh '''
                aws ecr get-login-password --region $AWS_REGION | docker login --username AWS --password-stdin $ECR_REGISTRY

                docker tag bookmyshow:$IMAGE_TAG $ECR_REGISTRY/$ECR_REPO:$IMAGE_TAG

                docker push $ECR_REGISTRY/$ECR_REPO:$IMAGE_TAG
                '''
            }
        }

        stage('Deploy to EKS using Ansible') {
            steps {
                sh '''
                aws eks update-kubeconfig --region $AWS_REGION --name bookmyshow-staging

                sed -i "s|image: .*|image: $ECR_REGISTRY/$ECR_REPO:$IMAGE_TAG|" deployment.yml

                ansible-playbook -i localhost, deploy-staging.yml
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                kubectl rollout status deployment/bms-app -n staging --timeout=300s
                kubectl get all -n staging
                '''
            }
        }
    }

    post {
        success {
            echo 'BookMyShow deployment successful!'
        }
        failure {
            echo 'Pipeline failed. Check console output.'
        }
    }
}
