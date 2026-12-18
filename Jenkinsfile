pipeline {
    agent any

    stages {
        stage('Install') {
            steps {
                sh 'docker run --rm -u "$(id -u):$(id -g)" -e npm_config_cache=/tmp/.npm -v "$WORKSPACE:/usr/app" -w /usr/app node:24-alpine npm install'
            }
        }

        stage('Unit Test') {
            steps {
                sh 'docker run --rm -v "$WORKSPACE:/usr/app" -w /usr/app node:24-alpine node --test'
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t cs406bkk26-final:${BUILD_NUMBER} .'
            }
        }

        stage('Deploy') {
            steps {
                sh 'docker rm -f my-app || true'
                sh 'docker run -d --name my-app -p 4444:4444 cs406bkk26-final:${BUILD_NUMBER}'
            }
        }
    }
}
