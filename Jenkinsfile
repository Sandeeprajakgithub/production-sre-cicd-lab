pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Code checked out from GitHub'
            }
        }

        stage('Python Version') {
            steps {
                sh 'python3 --version'
            }
        }
        stage('Create Virutal environment'){
            steps {
                sh 'python3 -m venv venv'
            }
        }
        stage('Install Dependencies') {
            steps {
                sh 'venv/bin/pip install -r requirements.txt'
            }
        }

        stage('Run Tests') {
            steps {
                sh 'venv/bin/pytest -v'
            }
        }
        
        // stage('SonarQube Analysis') {
        //     steps {
        //         withSonarQubeEnv('SonarQube') {
        //             sh '''
        //                 sonar-scanner \
        //                 -Dsonar.projectKey=production-sre-cicd-lab \
        //                 -Dsonar.sources=. \
        //                 -Dsonar.exclusions=venv/**,**/__pycache__/**,**/.pytest_cache/** \
        //                 -Dsonar.python.version=3.12
        //             '''
        //         }
        //     }
        // }
        stage('SonarQube Analysis') {
            steps {
                script {
                    def scannerHome = tool 'sonar-scanner'

                    withSonarQubeEnv('SonarQube') {
                        sh """
                            ${scannerHome}/bin/sonar-scanner \
                            -Dsonar.projectKey=production-sre-cicd-lab \
                            -Dsonar.sources=. \
                            -Dsonar.exclusions=venv/**,**/__pycache__/**,**/.pytest_cache/** \
                            -Dsonar.python.version=3.12
                        """
                    }
                }
            }
        }
        stage('Docker Build') {
            steps {
                sh 'docker build -t flask-cicd-app:$BUILD_NUMBER .'
            }
        }

        stage('Trivy Security Scan') {
            steps {
                sh '''
                    docker run --rm \
                    -v /var/run/docker.sock:/var/run/docker.sock \
                    aquasec/trivy:latest image \
                    --severity CRITICAL \
                    --exit-code 1 \
                    flask-cicd-app:$BUILD_NUMBER
                '''
            }
        }

        // stage('EC2 SSH Connectivity Test') {
        //     steps {
        //         withCredentials([file(
        //             credentialsId: 'ec2-ssh-key',
        //             variable: 'SSH_KEY'
        //         )]) {
        //             sh '''
        //                 chmod 600 "$SSH_KEY"

        //                 ssh -o StrictHostKeyChecking=accept-new \
        //                     -i "$SSH_KEY" \
        //                     ubuntu@13.235.79.246 \
        //                     "echo EC2 connection successful"
        //             '''
        //         }
        //     }
        // }

        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DOCKER_USERNAME',
                    passwordVariable: 'DOCKER_PASSWORD'
                )]) {
                    sh '''
                        echo "$DOCKER_PASSWORD" | docker login -u "$DOCKER_USERNAME" --password-stdin
                        docker tag flask-cicd-app:$BUILD_NUMBER $DOCKER_USERNAME/flask-cicd-app:$BUILD_NUMBER
                        docker push $DOCKER_USERNAME/flask-cicd-app:$BUILD_NUMBER
                        docker logout
                    '''
                }
            }
        }

        stage('Deploy to EC2') {
            steps {
                withCredentials([file(
                    credentialsId: 'ec2-ssh-key',
                    variable: 'SSH_KEY'
                )]) {
                    sh '''
                        ssh -o StrictHostKeyChecking=accept-new \
                            -i "$SSH_KEY" \
                            ubuntu@15.252.108.253 '
                                sudo docker pull dockerrajak/flask-cicd-app:'"$BUILD_NUMBER"'

                                sudo docker stop flask-cicd-app || true
                                sudo docker rm flask-cicd-app || true

                                sudo docker run -d \
                                    --name flask-cicd-app \
                                    --restart unless-stopped \
                                    -p 5000:5000 \
                                    dockerrajak/flask-cicd-app:'"$BUILD_NUMBER"'
                            '
                    '''
                }
            }
        }        
    }
}