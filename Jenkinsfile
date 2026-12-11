pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/saini-jyoti29/spring-petclinic.git'
            }
        }
        stage('Build Docker Image') {
            steps {
                sh 'chmod +x mvnw'
                sh './mvnw spring-boot:build-image -DskipTests -Dspring-boot.build-image.imageName=spring-petclinic:latest'
            }
        }
        stage('Deploy Container') {
            steps {
                sh 'docker stop petclinic-container || true'
                sh 'docker rm petclinic-container || true'
                sh 'docker run -d --name petclinic-container -p 8081:8080 spring-petclinic:latest'
            }
        }
    }
}
