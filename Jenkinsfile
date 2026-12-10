
pipeline {
    agent any

    options {
        timestamps()
        skipDefaultCheckout(true)
    }

    environment {
        IMAGE_TAG = "${BUILD_NUMBER}"
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
                echo 'GitHub checkout successful'
            }
        }

        stage('Build Docker Images') {
            steps {
                dir('RobotShop-Project-main') {
                    withCredentials([
                        usernamePassword(
                            credentialsId: 'dockerhub-creds',
                            usernameVariable: 'DOCKERHUB_USER',
                            passwordVariable: 'DOCKERHUB_TOKEN'
                        )
                    ]) {
                        sh '''
                            set -e

                            docker build \
                              -f docker/Dockerfile.node \
                              --build-arg APP_DIR=cart \
                              -t "$DOCKERHUB_USER/cart:$IMAGE_TAG" .

                            docker build \
                              -f docker/Dockerfile.node \
                              --build-arg APP_DIR=catalogue \
                              -t "$DOCKERHUB_USER/catalogue:$IMAGE_TAG" .

                            docker build \
                              -f docker/Dockerfile.node \
                              --build-arg APP_DIR=user \
                              -t "$DOCKERHUB_USER/user:$IMAGE_TAG" .

                            docker build \
                              -f docker/Dockerfile.payment \
                              -t "$DOCKERHUB_USER/payment:$IMAGE_TAG" .

                            docker build \
                              -f docker/Dockerfile.dispatch \
                              -t "$DOCKERHUB_USER/dispatch:$IMAGE_TAG" .

                            echo "Five images built successfully"
                        '''
                    }
                }
            }
        }

        stage('Verify Images') {
            steps {
                dir('RobotShop-Project-main') {
                    withCredentials([
                        usernamePassword(
                            credentialsId: 'dockerhub-creds',
                            usernameVariable: 'DOCKERHUB_USER',
                            passwordVariable: 'DOCKERHUB_TOKEN'
                        )
                    ]) {
                        sh '''
                            set -e

                            for SERVICE in cart catalogue user payment dispatch
                            do
                                docker image inspect \
                                  "$DOCKERHUB_USER/$SERVICE:$IMAGE_TAG"
                            done

                            echo "All five images verified"
                        '''
                    }
                }
            }
        }

        stage('Docker Hub Push') {
            steps {
                dir('RobotShop-Project-main') {
                    withCredentials([
                        usernamePassword(
                            credentialsId: 'dockerhub-creds',
                            usernameVariable: 'DOCKERHUB_USER',
                            passwordVariable: 'DOCKERHUB_TOKEN'
                        )
                    ]) {
                        sh '''
                            set -e

                            printf '%s' "$DOCKERHUB_TOKEN" |
                              docker login \
                                -u "$DOCKERHUB_USER" \
                                --password-stdin

                            for SERVICE in cart catalogue user payment dispatch
                            do
                                docker push \
                                  "$DOCKERHUB_USER/$SERVICE:$IMAGE_TAG"
                            done

                            docker logout
                        '''
                    }
                }
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Five Docker images pushed to Docker Hub!'
        }

        failure {
            echo 'FAILED: Check the console output.'
        }

        always {
            echo 'Pipeline execution completed.'
        }
    }
}
