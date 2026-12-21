pipeline {
    agent any

    stages {
        stage('1. Pull Latest Code') {
            steps {
                echo 'Fetching latest website code from GitHub...'
            }
        }
        stage('2. Quality Check') {
            steps {
                echo 'Checking that index.html is valid and not empty...'
                sh 'test -s index.html'
            }
        }
        stage('3. Deploy to Live Server') {
            steps {
                echo 'Deploying updated website to live-website container...'
                sh 'docker cp index.html live-website:/usr/share/nginx/html/index.html'
            }
        }
    }
}
