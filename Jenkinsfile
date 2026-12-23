pipeline {
    agent {
        label 'springboot'
    }
    stages {
        stage("Checkout") {
            steps {
                git branch: 'main', 
                    url: 'https://github.com/Naresh240/trigger_jenkins_pipeline.git'
            }
        }
        stage("Build") {
            steps {
                sh 'mvn clean ${params.MAVEN_GOAL}'
            }
        }
    }
}