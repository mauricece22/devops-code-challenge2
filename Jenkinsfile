pipeline {
    agent any

    environment {
        AWS_REGION = 'us-east-1'
        AWS_ACCOUNT = '533003975859'
        ECR_REPO = 'devops-challenge2-app'
        CLUSTER_NAME = 'devops-challenge2-cluster'
        HELM_RELEASE = 'challenge2'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build \
                      -t ${AWS_ACCOUNT}.dkr.ecr.${AWS_REGION}.amazonaws.com/${ECR_REPO}:latest \
                      ./app
                '''
            }
        }

        stage('Test Application') {
            steps {
                sh '''
                    docker rm -f challenge2-test 2>/dev/null || true
                    docker run -d --name challenge2-test -p 3001:3000 \
                      ${AWS_ACCOUNT}.dkr.ecr.${AWS_REGION}.amazonaws.com/${ECR_REPO}:latest

                    sleep 5
                    curl -f http://localhost:3001

                    docker rm -f challenge2-test
                '''
            }
        }

        stage('Push to ECR') {
            steps {
                withCredentials([[
                    $class: 'AmazonWebServicesCredentialsBinding',
                    credentialsId: 'aws-credentials'
                ]]) {
                    sh '''
                        aws ecr get-login-password --region ${AWS_REGION} | \
                        docker login --username AWS --password-stdin \
                        ${AWS_ACCOUNT}.dkr.ecr.${AWS_REGION}.amazonaws.com

                        docker push \
                        ${AWS_ACCOUNT}.dkr.ecr.${AWS_REGION}.amazonaws.com/${ECR_REPO}:latest
                    '''
                }
            }
        }

        stage('Deploy to EKS') {
            steps {
                withCredentials([[
                    $class: 'AmazonWebServicesCredentialsBinding',
                    credentialsId: 'aws-credentials'
                ]]) {
                    sh '''
                        aws eks update-kubeconfig \
                          --region ${AWS_REGION} \
                          --name ${CLUSTER_NAME}

                        helm upgrade --install ${HELM_RELEASE} ./helm/challenge2 \
                          --namespace default

                        kubectl rollout status deployment/challenge2 \
                          --timeout=180s
                    '''
                }
            }
        }
    }

    post {
        always {
            sh 'docker rm -f challenge2-test 2>/dev/null || true'
        }
    }
}