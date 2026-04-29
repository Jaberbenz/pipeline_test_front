pipeline {
    agent any

    environment {
        ACR_SERVER   = 'acrecomdev.azurecr.io'
        IMAGE_NAME   = "${ACR_SERVER}/frontend-crisisview"
        IMAGE_TAG    = "${BUILD_NUMBER}"
        VM_DEV_IP    = '10.0.2.4'
        VM_PROD_IP   = '10.0.3.4'
        VM_USER      = 'azureuser'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Lint') {
            steps {
                sh '''
                    docker build -t lint-$BUILD_NUMBER -f - . << 'EOF'
FROM node:20-alpine
WORKDIR /app
COPY . .
RUN npm install && npm run lint
EOF
                    docker rmi lint-$BUILD_NUMBER || true
                '''
            }
        }

        stage('Build DEV') {
            when { branch 'dev' }
            steps {
                withCredentials([string(credentialsId: 'vite-api-url-dev', variable: 'API_URL')]) {
                    sh 'docker build --build-arg VITE_API_URL=$API_URL -t $IMAGE_NAME:$IMAGE_TAG .'
                }
            }
        }

        stage('Build PROD') {
            when { branch 'prod' }
            steps {
                withCredentials([string(credentialsId: 'vite-api-url-prod', variable: 'API_URL')]) {
                    sh 'docker build --build-arg VITE_API_URL=$API_URL -t $IMAGE_NAME:$IMAGE_TAG .'
                }
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('sonarqube') {
                    sh "${tool 'sonar-scanner'}/bin/sonar-scanner"
                }
            }
        }

        stage('Trivy Scan') {
            steps {
                sh '''
                    docker run --rm \
                        -v /var/run/docker.sock:/var/run/docker.sock \
                        aquasec/trivy:latest image \
                        --severity HIGH,CRITICAL \
                        --no-progress \
                        --exit-code 0 \
                        $IMAGE_NAME:$IMAGE_TAG
                '''
            }
        }

        stage('Push ACR') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'acr-credentials',
                    usernameVariable: 'ACR_USER',
                    passwordVariable: 'ACR_PASS'
                )]) {
                    sh '''
                        docker login $ACR_SERVER -u $ACR_USER -p $ACR_PASS
                        docker tag $IMAGE_NAME:$IMAGE_TAG $IMAGE_NAME:latest
                        docker push $IMAGE_NAME:$IMAGE_TAG
                        docker push $IMAGE_NAME:latest
                    '''
                }
            }
        }

        stage('Deploy DEV') {
            when { branch 'dev' }
            steps {
                withCredentials([
                    sshUserPrivateKey(credentialsId: 'vm-app-ssh', keyFileVariable: 'SSH_KEY'),
                    usernamePassword(credentialsId: 'acr-credentials', usernameVariable: 'ACR_USER', passwordVariable: 'ACR_PASS')
                ]) {
                    sh '''
                        ssh -i $SSH_KEY -o StrictHostKeyChecking=no $VM_USER@$VM_DEV_IP "
                            docker login $ACR_SERVER -u $ACR_USER -p $ACR_PASS
                            docker stop frontend 2>/dev/null || true
                            docker rm frontend 2>/dev/null || true
                            docker pull $IMAGE_NAME:latest
                            docker run -d --name frontend --restart always -p 3000:3000 $IMAGE_NAME:latest
                            echo 'Frontend DEV deploye'
                        "
                    '''
                }
            }
        }

        stage('Deploy PROD') {
            when { branch 'prod' }
            steps {
                withCredentials([
                    sshUserPrivateKey(credentialsId: 'vm-app-ssh', keyFileVariable: 'SSH_KEY'),
                    usernamePassword(credentialsId: 'acr-credentials', usernameVariable: 'ACR_USER', passwordVariable: 'ACR_PASS')
                ]) {
                    sh '''
                        ssh -i $SSH_KEY -o StrictHostKeyChecking=no $VM_USER@$VM_PROD_IP "
                            docker login $ACR_SERVER -u $ACR_USER -p $ACR_PASS
                            docker stop frontend 2>/dev/null || true
                            docker rm frontend 2>/dev/null || true
                            docker pull $IMAGE_NAME:latest
                            docker run -d --name frontend --restart always -p 3000:3000 $IMAGE_NAME:latest
                            echo 'Frontend PROD deploye'
                        "
                    '''
                }
            }
        }
    }

    post {
        always {
            sh 'docker rmi $IMAGE_NAME:$IMAGE_TAG || true'
            script {
                writeFile file: 'build-report.txt', text: """================================================
  BUILD REPORT - frontend-crisisview
================================================
  Job         : ${env.JOB_NAME}
  Build       : #${env.BUILD_NUMBER}
  Branch      : ${env.GIT_BRANCH}
  Commit      : ${env.GIT_COMMIT}
  Date        : ${new Date().format('yyyy-MM-dd HH:mm:ss')}
  Status      : ${currentBuild.currentResult}
  Image       : ${env.IMAGE_NAME}:${env.IMAGE_TAG}
  Duration    : ${currentBuild.durationString}
================================================
"""
            }
            archiveArtifacts artifacts: 'build-report.txt', fingerprint: true
        }
    }
}
