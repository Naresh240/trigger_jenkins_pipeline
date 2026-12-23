pipeline {
    agent {
        label 'springboot'
    }
    parameters {
        // string(name: 'MAVEN_GOAL', defaultValue: 'install', description: 'Maven goal to execute')
        choice(name: 'MAVEN_GOAL', choices: ['install', 'package'], description: 'Maven goal to execute')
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
                sh 'mvn clean ${MAVEN_GOAL}'
            }
        }
    }
}