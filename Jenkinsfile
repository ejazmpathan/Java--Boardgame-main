pipeline {
    agent any
    tools {
        jdk 'java 17'
        maven 'maven3.6'
    }

    stages {
        stage('git checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/ejazmpathan/Java--Boardgame-main.git'
            }
        }
        
        stage('Compile') {
            steps {
                sh 'mvn compile'
            }
        }
        
        stage('test') {
            steps {
                sh 'mvn test'
            }
        }
        
        stage('build project') {
            steps {
                sh 'mvn package'
            }
        }
    }
}
