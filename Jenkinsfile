pipeline {
    agent any
    stages {
        stage("Checkout") {
            steps {
                git branch: 'main', 
                    url: 'https://github.com/Naresh240/trigger_jenkins_pipeline.git'
            }
        }
        stage("Build") {
            steps {
                sh 'mvn clean package'
            }
        }
    }
}