pipeline {
    agent any
    stages {
        stage('Build Docker') {
            steps {
                sh 'docker build -t myapp .'
            }
        }
        stage('Run Container') {
            steps {
                sh 'docker run --rm myapp'
            }
        }
    }
}
