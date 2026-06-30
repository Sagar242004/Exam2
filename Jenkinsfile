pipeline {
    agent any

    tools {
        maven 'Maven3'
    }

    stages {

        stage('Clone') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t exam1 .'
            }
        }
         stage('Build Container') {
                    steps {
                        sh 'docker run exam1 '
                        sh ' docker stop exam1'
                    }
                }
    }
}
