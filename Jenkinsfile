pipeline {
    agent any
    stages {
        stage('Clone Code') {
            steps {
                git url: 'git@github.com:Sarumathiy_C_K/jenkins-ci-cd1.git',
                    branch: 'main',
                    credentialsId: 'github-ssh'
            }
        }
        stage('Build') {
            steps {
                echo 'Building project...'
            }
        }
        stage('Test') {
            steps {
                echo 'Running tests...'
            }
        }
        stage('Deploy') {
            steps {
                echo 'Deploying to Vercel...'
            }
        }
    }
}
