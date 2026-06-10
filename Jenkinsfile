pipeline {
    agent any

    environment {
        IMAGE = "username/adk-agent"
    }

    stages {

        stage('Checkout') {
            steps {
                git '<repo-url>'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t $IMAGE:$BUILD_NUMBER .'
            }
        }

        stage('Push Docker Image') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    sh '''
                    echo $DOCKER_PASS | docker login -u $DOCKER_USER --password-stdin
                    docker push $IMAGE:$BUILD_NUMBER
                    '''
                }
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                docker stop adk-agent || true
                docker rm adk-agent || true

                docker run -d \
                --name adk-agent \
                -p 8000:8000 \
                $IMAGE:$BUILD_NUMBER
                '''
            }
        }
    }
}
