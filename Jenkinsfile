
pipeline {
    agent any

    environment {
        DOCKER_IMAGE = 'ayana04/jenkins-k8s-demo1'
        KUBECONFIG = 'C:\\Users\\ayana\\.kube\\config'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Source code checked out from GitHub'
            }
        }

        stage('Build Docker Image') {
            steps {
                bat '''
                    docker build -t %DOCKER_IMAGE%:%BUILD_NUMBER% .
                '''
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    bat '''
                        @echo off

                        echo Logging in to Docker Hub...

                        echo %DOCKER_PASS% | docker login -u %DOCKER_USER% --password-stdin

                        if errorlevel 1 exit /b 1

                        echo Pushing Docker image...

                        docker push %DOCKER_IMAGE%:%BUILD_NUMBER%

                        if errorlevel 1 exit /b 1

                        docker logout
                    '''
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                bat '''
                    @echo off

                    echo Checking Kubernetes connection...

                    kubectl get nodes

                    if errorlevel 1 exit /b 1

                    echo Applying Kubernetes configuration...

                    kubectl apply -f k8s/

                    if errorlevel 1 exit /b 1

                    echo Updating deployment image...

                    kubectl set image deployment/jenkins-demo nginx=%DOCKER_IMAGE%:%BUILD_NUMBER%

                    if errorlevel 1 exit /b 1

                    echo Waiting for deployment...

                    kubectl rollout status deployment/jenkins-demo --timeout=180s

                    if errorlevel 1 exit /b 1

                    echo Checking deployment...

                    kubectl get pods

                    kubectl get services
                '''
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Docker image pushed and Kubernetes deployment completed!'
        }

        failure {
            echo 'FAILED: Check the Jenkins console output for the error.'
        }
    }
}
    
