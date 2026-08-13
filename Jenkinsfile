pipeline {
    agent any

    stages {
        stage('Checkout Code') {
            steps {
                echo '=== Dang lay code moi nhat tu GitHub ==='
            }
        }
        
        stage('Install Dependencies') {
            steps {
                echo '=== Dang cai dat cac thu vien npm ==='
                bat 'npm install'
            }
        }

        stage('Build Project') {
            steps {
                echo '=== Dang Build project React ==='
                bat 'npm run build'
            }
        }
    }
}