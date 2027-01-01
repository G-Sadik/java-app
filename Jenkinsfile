pipeline {
    agent any

    environment {
        SCANNER_HOME = tool 'sonar'
        IMAGE_NAME = 'sadik18/java'
        IMAGE_TAG = 'v1'
        IMAGE_FULL = "${IMAGE_NAME}:${IMAGE_TAG}"
        CONTAINER_NAME = 'j1'
        APP_PORT = '5000'
    }

    stages {
        stage('cleanWS') {
            steps {
                cleanWs()
            }
        }
        stage('code') {
            steps {
                git 'https://github.com/G-Sadik/java-app'
            }
        }

        stage('build') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('QAT') {
            steps {
                withSonarQubeEnv('sonar') {
                    sh '''$SCANNER_HOME/bin/sonar-scanner \
                    -Dsonar.projectName=java-project \
                    -Dsonar.projectKey=java-project'''
                }
            }
        }

        stage('trivy-fs') {
            steps {
                sh 'trivy fs . > trivyfs.txt'
            }
        }

        stage('nexus') {
            steps {
                nexusArtifactUploader artifacts: [[artifactId: 'myapp', classifier: '', file: 'target/myapp.war', type: 'war']], credentialsId: 'nexus', groupId: 'com.example', nexusUrl: 'localhost:8081', nexusVersion: 'nexus3', protocol: 'http', repository: 'java-project', version: '1.0.0'
            }
        }

        stage('docker-img') {
            steps {
                sh "docker build -f dockerfile -t ${IMAGE_FULL} ."
            }
        }

        stage('image-scan') {
            steps {
                sh "trivy image ${IMAGE_FULL} > trivyimage.txt"
            }
        }

        stage('image-push') {
            steps {
                script {
                    withDockerRegistry(credentialsId: 'dockerhub') {
                        sh "docker push ${IMAGE_FULL}"
                    }
                }
            }
        }

        stage('deploy-container') {
            steps {
                sh "docker rm ${CONTAINER_NAME} -f || true"
                sh "docker run -d --name ${CONTAINER_NAME} -p ${APP_PORT}:8080 ${IMAGE_FULL}"
            }
        }
    }
}
