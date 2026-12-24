pipeline {
    agent any

    environment {
        IMAGE_NAME = '1258394567/my-portfolio'
        CONTAINER_NAME = 'portfolio-production'
        APP_PORT = '8085'
        PREVIOUS_IMAGE_ID = ''
        DEPLOYMENT_ATTEMPTED = 'false'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Source code is available!'
                sh 'git status --short'
            }
        }

        stage('Backup Previous Version') {
            steps {
                script {
                    env.PREVIOUS_IMAGE_ID = sh(
                        script: "docker inspect ${CONTAINER_NAME} --format='{{.Image}}'",
                        returnStdout: true
                    ).trim()

                    echo "Previous image ID: ${env.PREVIOUS_IMAGE_ID}"
                }
            }
        }

        stage('Build') {
            steps {
                sh '''
                    docker build \
                    -t ${IMAGE_NAME}:${BUILD_NUMBER} .
                '''
            }
        }

        stage('Test') {
            steps {
                sh '''
                    docker run --rm \
                    ${IMAGE_NAME}:${BUILD_NUMBER} \
                    sh -c 'test -s /usr/share/nginx/html/index.html && nginx -t'
                '''
            }
        }

        stage('Deploy') {
            steps {
                script {
                    env.DEPLOYMENT_ATTEMPTED = 'true'
                }

                sh '''
                    docker rm -f ${CONTAINER_NAME} || true

                    docker run -d \
                    --restart unless-stopped \
                    --name ${CONTAINER_NAME} \
                    -p ${APP_PORT}:80 \
                    ${IMAGE_NAME}:${BUILD_NUMBER}
                '''
            }
        }

        stage('Health Check') {
            steps {
                sh '''
                    for i in $(seq 1 10); do
                        if curl -fsS http://localhost:${APP_PORT}/; then
                            echo "Application is healthy!"
                            exit 0
                        fi

                        echo "Waiting for application..."
                        sleep 3
                    done

                    echo "Health check failed!"
                    exit 1
                '''
            }
        }
    }

    post {

        success {
            echo 'Deployment successful!'
            echo 'New portfolio version is running.'
        }

        failure {
            echo 'Pipeline failed! Checking rollback...'

            script {
                if (env.DEPLOYMENT_ATTEMPTED == 'true') {

                    if (env.PREVIOUS_IMAGE_ID?.trim()) {

                        sh '''
                            echo "Starting rollback..."

                            docker rm -f ${CONTAINER_NAME} || true

                            docker run -d \
                            --restart unless-stopped \
                            --name ${CONTAINER_NAME} \
                            -p ${APP_PORT}:80 \
                            ${PREVIOUS_IMAGE_ID}

                            echo "Verifying rollback..."

                            for i in $(seq 1 10); do
                                if curl -fsS http://localhost:${APP_PORT}/; then
                                    echo "Rollback successful!"
                                    exit 0
                                fi

                                sleep 3
                            done

                            echo "Rollback started but health check failed!"
                            exit 1
                        '''

                    } else {
                        echo 'No previous image available for rollback!'
                    }

                } else {
                    echo 'Deployment was not attempted. Production remains unchanged.'
                }
            }
        }
    }
}
