pipeline {
    agent any

    stages {
        stage('Build') {
            
            agent {
                docker{image 'node:26.13.1'
                reUseNode true}
            }
            steps {
                sh '''
                    ls -la
                    node --version
                    npm --version
                    npm ci
                    npm run build
                    ls -la
                '''
            }
        }
    }
}
