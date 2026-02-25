pipeline {
    agent any

    environment {
        IMAGE_NAME = "jenkins-nginx-demo"
        CONTAINER_NAME = "jenkins-nginx-container"
    }

    stages {

        stage('Clean Old Container') {
            steps {
                script {
                    sh "docker rm -f ${CONTAINER_NAME} || true"
                }
            }
        }

        stage('Build Docker Image') {
            steps {
                sh "docker build -t ${IMAGE_NAME} ."
            }
        }

        stage('Run Docker Container') {
            steps {
                sh "docker run -d -p 9090:80 --name ${CONTAINER_NAME} ${IMAGE_NAME}"
            }
        }

        stage('Verify Running Container') {
            steps {
                sh "docker ps"
            }
        }
    }
}