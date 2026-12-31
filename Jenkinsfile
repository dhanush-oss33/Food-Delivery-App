
pipeline {
    agent any

    stages {

        stage('Checkout Source Code') {
            steps {
                git branch: 'main',
                url: 'https://github.com/dhanush-oss33/Food-Delivery-App.git'
            }
        }

        stage('Verify Application Files') {
            steps {
                bat '''
                if not exist index.html exit /b 1
                if not exist style.css exit /b 1
                if not exist script.js exit /b 1
                echo All application files verified
                '''
            }
        }

        stage('Generate Build Artifact') {
            steps {
                powershell '''
                New-Item -ItemType Directory -Force -Path build
                Copy-Item index.html, style.css, script.js -Destination build
                Compress-Archive -Path build\\* -DestinationPath Food-Delivery-App.zip -Force
                '''
            }
        }

        stage('Upload Build Artifact') {
            steps {
                archiveArtifacts artifacts: 'Food-Delivery-App.zip',
                fingerprint: true
            }
        }
    }
}
