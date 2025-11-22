pipeline {
    agent {
        label 'agent-01'
    }
    tools {
        maven 'maven-354'
        jdk 'jdk-11'
    }
    environment{
        DOCKER_USER = credentials('docker-username')
        DOCKER_PASS = credentials('docker-password')
    }
    stages {
        stage("Build Java App"){
            steps{
                sh "java --version"
                sh "mvn package install"
            }
        }
        stage("Build Docker Image"){
            steps{
                sh "docker build -t hassaneid/iti-java:v${TAG_VERSION} ."
            }
        }
        stage("Docker Deploy"){
            steps{
                sh "docker run -d -p 8090:8090 --name iti-java hassaneid/iti-java:v${TAG_VERSION}"
            }
        }
    }
}