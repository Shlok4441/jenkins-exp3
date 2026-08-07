pipeline {
    agent any

    stages {

        stage('Build') {
            steps {
                echo 'Building Project...'
                sh 'javac Hello.java'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing Project...'
                sh 'java Hello'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploy Stage Completed'
            }
        }
    }
}
