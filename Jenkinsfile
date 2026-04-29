pipeline {
    agent any

    environment {
        ACR_SERVER      = 'acrecomdev.azurecr.io'
        IMAGE_NAME      = "${ACR_SERVER}/frontend-crisisview"
        IMAGE_TAG       = "${BUILD_NUMBER}"
        STORAGE_ACCOUNT = 'stecomdevsmm0fn'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('sonarqube') {
                    sh "${tool 'sonar-scanner'}/bin/sonar-scanner"
                }
            }
        }

        stage('Build DEV') {
            when { branch 'dev' }
            steps {
                withCredentials([string(credentialsId: 'vite-api-url-dev', variable: 'API_URL')]) {
                    sh "docker build --build-arg VITE_API_URL=${API_URL} -t ${IMAGE_NAME}:${IMAGE_TAG} ."
                }
            }
        }

        stage('Build PROD') {
            when { branch 'prod' }
            steps {
                withCredentials([string(credentialsId: 'vite-api-url-prod', variable: 'API_URL')]) {
                    sh "docker build --build-arg VITE_API_URL=${API_URL} -t ${IMAGE_NAME}:${IMAGE_TAG} ."
                }
            }
        }

        stage('Trivy Scan') {
            steps {
                sh """
                    docker run --rm \
                        -v /var/run/docker.sock:/var/run/docker.sock \
                        aquasec/trivy:latest image \
                        --severity HIGH,CRITICAL \
                        --no-progress \
                        --exit-code 0 \
                        ${IMAGE_NAME}:${IMAGE_TAG}
                """
            }
        }

        stage('Push ACR') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'acr-credentials',
                    usernameVariable: 'ACR_USER',
                    passwordVariable: 'ACR_PASS'
                )]) {
                    sh """
                        docker login ${ACR_SERVER} -u ${ACR_USER} -p ${ACR_PASS}
                        docker tag ${IMAGE_NAME}:${IMAGE_TAG} ${IMAGE_NAME}:latest
                        docker push ${IMAGE_NAME}:${IMAGE_TAG}
                        docker push ${IMAGE_NAME}:latest
                    """
                }
            }
        }

        stage('Deploy DEV — Blob Storage') {
            when {
                branch 'dev'
            }
            steps {
                withCredentials([string(credentialsId: 'storage-account-key', variable: 'STORAGE_KEY')]) {
                    sh """
                        docker create --name tmp-frontend ${IMAGE_NAME}:${IMAGE_TAG}
                        docker cp tmp-frontend:/usr/share/nginx/html ./dist
                        docker rm tmp-frontend

                        docker run --rm \
                            --volumes-from jenkins \
                            mcr.microsoft.com/azure-cli \
                            az storage blob upload-batch \
                                --account-name ${STORAGE_ACCOUNT} \
                                --account-key '${STORAGE_KEY}' \
                                --destination '\$web' \
                                --source ${WORKSPACE}/dist \
                                --overwrite
                    """
                }
            }
        }

        stage('Deploy PROD — Blob Storage') {
            when {
                branch 'prod'
            }
            steps {
                withCredentials([string(credentialsId: 'storage-account-key', variable: 'STORAGE_KEY')]) {
                    sh """
                        docker create --name tmp-frontend ${IMAGE_NAME}:${IMAGE_TAG}
                        docker cp tmp-frontend:/usr/share/nginx/html ./dist
                        docker rm tmp-frontend

                        docker run --rm \
                            --volumes-from jenkins \
                            mcr.microsoft.com/azure-cli \
                            az storage blob upload-batch \
                                --account-name ${STORAGE_ACCOUNT} \
                                --account-key '${STORAGE_KEY}' \
                                --destination '\$web' \
                                --source ${WORKSPACE}/dist \
                                --overwrite
                    """
                }
            }
        }
    }

    post {
        always {
            sh "docker rmi ${IMAGE_NAME}:${IMAGE_TAG} || true"
            sh "rm -rf dist || true"
        }
    }
}
// efuhiezufhiez