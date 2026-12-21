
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
                    if errorlevel 1 exit /b 1

                    copy /Y index.html dist\\
                    if errorlevel 1 exit /b 1

                    copy /Y style.css dist\\
                    if errorlevel 1 exit /b 1

                    copy /Y script.js dist\\
                    if errorlevel 1 exit /b 1
                '''
            }
        }

        stage('Archive Website') {
            steps {
                archiveArtifacts artifacts: 'dist/**',
                                 fingerprint: true
            }
        }

        stage('Deploy to IIS') {
            steps {
                bat '''
                    copy /Y dist\\index.html C:\\inetpub\\JenkinsDevOps\\
                    if errorlevel 1 exit /b 1

                    copy /Y dist\\style.css C:\\inetpub\\JenkinsDevOps\\
                    if errorlevel 1 exit /b 1

                    copy /Y dist\\script.js C:\\inetpub\\JenkinsDevOps\\
                    if errorlevel 1 exit /b 1
                '''
                echo 'Website deployed to IIS successfully'
            }
        }

        stage('Verify IIS Website') {
            steps {
                bat '''
                    curl.exe --fail --silent --show-error --max-time 15 http://127.0.0.1:8085/
                    if errorlevel 1 exit /b 1
                '''
                echo 'IIS website is accessible successfully'
            }
        }
    }

    post {
        success {
            echo 'CI/CD Pipeline completed successfully'
        }

        failure {
            echo 'Pipeline failed. Check console output.'
        }
    }
}
