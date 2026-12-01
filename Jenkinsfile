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
        stage('Docker Build') {
            steps {
                sh 'docker build -t flask-cicd-app:$BUILD_NUMBER .'
            }
        }

        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DOCKER_USERNAME',
                    passwordVariable: 'DOCKER_PASSWORD'
                )]) {
                    sh '''
                        docker login -u "$DOCKER_USERNAME" --password-stdin <<< "$DOCKER_PASSWORD"
                        docker tag flask-cicd-app:$BUILD_NUMBER dockerrajak/flask-cicd-app:$BUILD_NUMBER
                        docker push dockerrajak/flask-cicd-app:$BUILD_NUMBER
                    '''
                }
            }
        }
    }
}