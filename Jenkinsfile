
pipeline {
    agent any

    options {
        timestamps()
    }

    environment {
        IMAGE_TAG = "${BUILD_NUMBER}"
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
                echo 'Project downloaded successfully'
            }
        }

        stage('Build Docker Images') {
            steps {
                sh '''
                    set -e

                    echo "Building Cart"
                    docker build \
                      -f docker/Dockerfile.node \
                      --build-arg APP_DIR=cart \
                      -t ${DOCKERHUB_USER}/cart:${IMAGE_TAG} .

                    echo "Building Catalogue"
                    docker build \
                      -f docker/Dockerfile.node \
                      --build-arg APP_DIR=catalogue \
                      -t ${DOCKERHUB_USER}/catalogue:${IMAGE_TAG} .

                    echo "Building User"
                    docker build \
                      -f docker/Dockerfile.node \
                      --build-arg APP_DIR=user \
                      -t ${DOCKERHUB_USER}/user:${IMAGE_TAG} .

                    echo "Building Payment"
                    docker build \
                      -f docker/Dockerfile.payment \
                      -t ${DOCKERHUB_USER}/payment:${IMAGE_TAG} .

                    echo "Building Dispatch"
                    docker build \
                      -f docker/Dockerfile.dispatch \
                      -t ${DOCKERHUB_USER}/dispatch:${IMAGE_TAG} .

                    echo "Building Ratings"
                    docker build \
                      -f docker/Dockerfile.ratings \
                      -t ${DOCKERHUB_USER}/ratings:${IMAGE_TAG} .
                '''
            }
        }

        stage('Verify Images') {
            steps {
                sh '''
                    set -e
                    docker image inspect \
                      ${DOCKERHUB_USER}/cart:${IMAGE_TAG}
                    docker image inspect \
                      ${DOCKERHUB_USER}/catalogue:${IMAGE_TAG}
                    docker image inspect \
                      ${DOCKERHUB_USER}/user:${IMAGE_TAG}
                    docker image inspect \
                      ${DOCKERHUB_USER}/payment:${IMAGE_TAG}
                    docker image inspect \
                      ${DOCKERHUB_USER}/dispatch:${IMAGE_TAG}
                    docker image inspect \
                      ${DOCKERHUB_USER}/ratings:${IMAGE_TAG}

                    echo "All six images verified successfully"
                '''
            }
        }

        stage('Docker Hub Login and Push') {
            steps {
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
                            --username "$DOCKERHUB_USER" \
                            --password-stdin

                        for SERVICE in cart catalogue user payment dispatch ratings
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

    post {
        success {
            echo 'SUCCESS: All six images built and pushed!'
        }

        failure {
            echo 'FAILED: Check the Jenkins console output.'
        }

        always {
            echo 'Pipeline execution completed.'
        }
    }
}
