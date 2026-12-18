
pipeline {
    agent any

    environment {
        JAVA_HOME = 'C:\\Program Files\\Java\\jdk-17'
        PATH = "${JAVA_HOME}\\bin;${env.PATH}"
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out source code'
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Starting MuleSoft Maven Build'

                bat '"C:\\Program Files\\apache-maven-3.9.15\\bin\\mvn.cmd" -s "C:\\Users\\admin\\.m2\\settings.xml" clean verify -DskipMunitTests=false -DskipTests=false'
            }
        }

        stage('Build Verification') {
            steps {
                echo 'Build and MUnit verification completed successfully'

                archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully'
        }

        failure {
            echo 'Pipeline failed. Check Console Output'
        }
    }
}
