pipeline {
    agent any

    options {
        skipDefaultCheckout()
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                echo 'GitHub repository downloaded successfully'
            }
        }

        stage('Validate Website') {
            steps {
                bat '''
                    if not exist index.html exit /b 1
                    if not exist style.css exit /b 1
                    if not exist script.js exit /b 1
                    echo Website files validated successfully
                '''
            }
        }

        stage('Build Website') {
            steps {
                bat '''
                    if not exist dist mkdir dist
                    copy /Y index.html dist\\
                    copy /Y style.css dist\\
                    copy /Y script.js dist\\
                '''
            }
        }

        stage('Archive Website') {
            steps {
                archiveArtifacts artifacts: 'dist/**',
                                 fingerprint: true
            }
        }
    }

    post {
        success {
            echo 'Website build completed successfully'
        }

        failure {
            echo 'Pipeline failed. Check console output.'
        }
    }
}