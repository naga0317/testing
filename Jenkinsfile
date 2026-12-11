
pipeline {
    agent any

    stages {
        stage('Checkout Code') {
            steps {
                git branch: 'master',
                    url: 'https://github.com/naga0317/testing.git'
            }
        }

        stage('Compile C Program') {
            steps {
                sh 'gcc main.c -o main'
            }
        }

        stage('Run C Program') {
            steps {
                sh './main'
            }
        }
    }

    post {
        success {
            echo 'C program executed successfully!'
        }
        failure {
            echo 'Build failed. Check console output.'
        }
    }
}

