pipeline {
    agent any

    environment {
        DOCKERHUB_USER = 'sarradraouil'
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/draouilsarra-commits/MyAppReact-docker.git'
            }
        }

        stage('Build Server Image') {
            steps {
                bat 'docker build -t %DOCKERHUB_USER%/mern-server:latest ./Server'
            }
        }

        stage('Build Client Image') {
            steps {
                bat 'docker build -t %DOCKERHUB_USER%/mern-client:latest ./Client'
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub', usernameVariable: 'DH_USER', passwordVariable: 'DH_PASS')]) {
                    bat 'echo %DH_PASS%| docker login -u %DH_USER% --password-stdin'
                    bat 'docker push %DOCKERHUB_USER%/mern-server:latest'
                    bat 'docker push %DOCKERHUB_USER%/mern-client:latest'
                }
            }
        }
    }
}