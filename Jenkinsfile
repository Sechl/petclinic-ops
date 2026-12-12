pipeline {
    agent any

    tools {
        maven 'Maven' // Skonfigurowane w globalnej konfiguracji narzedzi Jenkinsa
        jdk 'Java' // Skonfigurowane w globalnej konfiguracji narzedzi Jenkinsa
    }

    environment {
        // Zdefiniowanie JAVA_HOME moze byc opcjonalne, w zaleznosci od konfiguracji Jenkinsa.
        JAVA_HOME = tool 'Java'
    }

    stages {
        stage('Initialize') {
            steps {
                bat 'echo Pipeline started'
            }
        }

        stage('Checkout') {
            steps {
                git url: 'https://github.com/spring-projects/spring-petclinic.git', branch: 'main'
            }
        }

        stage('Build') {
            steps {
                bat '.\\mvnw.cmd clean package'
            }
        }

        stage('Test') {
            steps {
                bat '.\\mvnw.cmd test'
            }
            post {
                always {
                    junit 'target\\surefire-reports\\*.xml' // Publikuje raport wynikow testu JUnit
                }
            }
        }
    }
}
