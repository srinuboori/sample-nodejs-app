pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/srinuboori/sample-nodejs-app.git'
            }
        }
        stage('Build') {
            steps {
                echo "Building Node.js app..."
                sh 'node app.js'
            }
        }
        stage('Test') {
            steps {
                echo "Running tests..."
                sh 'echo "No tests yet"'
            }
        }
        stage('Deploy') {
            steps {
                echo "Deploy stage (placeholder)"
            }
        }
    }
}
