pipeline {
    agent {
        docker { image 'node:24' }
    }

    stages {
        stage('Unit Test') {
            steps {
                sh 'npm install'
                sh 'node --test'
            }
        }
    }
}
