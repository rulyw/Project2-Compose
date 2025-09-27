pipeline {
    agent {
        // Use Node 16 Docker image as the build agent
        docker {
            image 'node:16'  // Node.js 16 Docker image
            args '-u root:root'  // Run as root user for necessary permissions
        }
    }

    environment {
        REGISTRY = "docker.io"
        IMAGE_NAME = "rulyw/project2"    
    }

    stages {
        stage('Install Dependencies') {
            steps {
                script {
                    // Install dependencies using npm
                    sh 'npm install --save'
                }
            }
        }

        stage('Run Unit Tests') {
            steps {
                script {
                    // Run unit tests
                    sh 'npm test'
                }
            }
        }

        stage('Scan for Vulnerabilities') {
            steps {
                script {
                    // Install Snyk and run vulnerability scan
                    sh 'npm install -g snyk'  // Install Snyk CLI
                    sh 'snyk test'  // Run the vulnerability scan

                    // Fail the pipeline if High/Critical vulnerabilities are found
                    sh 'snyk test --all-projects --fail-on=high'
                }
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    // Build Docker image
                    sh "docker build -t ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} ."
                }
            }
        }

        stage('Push Docker Image') {
            steps {
                script {
                    // Log into Docker registry and push the image
                    withCredentials([usernamePassword(credentialsId: 'docker-credentials', usernameVariable: 'DOCKER_USERNAME', passwordVariable: 'DOCKER_PASSWORD')]) {
                        sh "docker login -u ${DOCKER_USERNAME} -p ${DOCKER_PASSWORD} ${REGISTRY}"
                        sh "docker push ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER}"
                    }
                }
            }
        }
    }

    post {
        always {
            // Clean up Docker images after the pipeline run
            sh "docker system prune -f"
        }
        success {
            echo 'Build and deployment successful!'
        }
        failure {
            echo 'Build or deployment failed.'
        }
    }
}
