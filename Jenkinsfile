pipeline {
    agent any

    stages {
        stage('Checkout Code') {
            steps {
                echo 'Successfully pulled code from GitHub!'
                sh 'ls -la'
            }
        }
        stage('Build') {
            steps {
                echo 'Building the application...'
            }
        }
        stage('Test') {
            steps {
                echo 'Running automated tests...'
            }
        }
        stage('Deploy') {
            steps {
                echo 'Deploying to Cloud Server!'
            }
        }
    }
}
